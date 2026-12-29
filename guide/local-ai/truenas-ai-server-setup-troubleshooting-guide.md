# TrueNAS AI Server Setup & Troubleshooting Guide

This guide documents the **RX 580 (`llama-rx580`)** and **LiteLLM Proxy (`litellm-proxy`)** stack running on TrueNAS via Dockge.

---

## 1. Hardware & Directory Layout

* **Host IP:** `[HOST_SERVER_IP]`
* **CPU:** 8 physical cores / 16 logical threads (allocated: 6 gen threads, 8 batch threads)
* **GPU:** AMD RX 580 (8GB VRAM, Vulkan backend)
* **Model:** Qwen 4 35B A3B Uncensored (`IQ4_XS`, 2 shards) + Repair LoRA

### Folder Structure (`/mnt/[ZFS_DATASET]`)

```text
/mnt/[ZFS_DATASET]/
├── models/
│   └── qwen4-35b-a3b/
│       ├── Qwen4-35B-A3B-Uncensored-AD-IQ4_XS-00001-of-00002.gguf
│       └── Qwen4-35B-A3B-Uncensored-AD-IQ4_XS-00002-of-00002.gguf
├── loras/
│   └── Qwen4-35B-A3B-Uncensored-Repair-LoRA.gguf
├── cache/               # SSD prompt KV cache storage
└── litellm/
    └── config.yaml      # LiteLLM routing config
```

Ensure the cache folder exists and has proper ownership:

```bash
sudo mkdir -p /mnt/[ZFS_DATASET]/cache
sudo chown -R truenas_admin:truenas_admin /mnt/[ZFS_DATASET]/cache
```

---

## 2. Configuration Files

### A. LiteLLM Config (`/mnt/[ZFS_DATASET]/litellm/config.yaml`)

Routes `rx580/*` locally and `m4000/*` to the Ubuntu server. Includes `drop_params: true` for OpenClaw compatibility and a 900s timeout for cold prompt ingestion.

```yaml
model_list:
  - model_name: "rx580/*"
    litellm_params:
      model: "openai/*"
      api_base: http://llama-rx580:8081/v1
      api_key: "sk-local"

  - model_name: "m4000/*"
    litellm_params:
      model: "openai/*"
      api_base: http://[HOST_SERVER_IP]/v1
      api_key: "sk-local"

litellm_settings:
  drop_params: true
  request_timeout: 900
```

### B. Dockge `.env`

```env
DATASET_DIR=/mnt/[ZFS_DATASET]
LLAMA_PORT=8081

# RX 580 Router & Performance Settings
RX580_MODELS_MAX=1
RX580_CTX_SIZE=32768
RX580_CPU_MOE=28
RX580_RAM_LIMIT=18g
RX580_IDLE_SECONDS=1800
```

*(Tip: Lower `RX580_IDLE_SECONDS` to `300` if you want VRAM freed quickly for Jellyfin transcoding, or keep at `1800` to avoid cold-start prompt reloads during active sessions.)*

### C. Dockge `compose.yaml` (`llama-rx580` service)

```yaml
services:
  llama-rx580:
    image: ghcr.io/ggml-org/llama.cpp:server-vulkan
    container_name: llama-rx580
    restart: unless-stopped
    mem_limit: ${RX580_RAM_LIMIT}
    devices:
      - /dev/dri/card0:/dev/dri/card0
      - /dev/dri/renderD128:/dev/dri/renderD128
    volumes:
      - ${DATASET_DIR}/models:/models
      - ${DATASET_DIR}/loras:/loras
      - ${DATASET_DIR}/cache:/cache
    ports:
      - "${LLAMA_PORT}:8081"
    command: >
      --models-dir /models
      --models-max ${RX580_MODELS_MAX}
      --sleep-idle-seconds ${RX580_IDLE_SECONDS}
      --threads 6
      --threads-batch 8
      --lora /loras/Qwen4-35B-A3B-Uncensored-Repair-LoRA.gguf
      --load-mode none
      --batch-size 2048
      --ubatch-size 1024
      --slot-save-path /cache
      --moe-cache-mib 2048
      --host 0.0.0.0
      --port 8081
      --ctx-size ${RX580_CTX_SIZE}
      --n-gpu-layers 99
      --n-cpu-moe ${RX580_CPU_MOE}
      --cache-type-k q8_0
      --cache-type-v q8_0
      --flash-attn on
```

---

## 3. Verification & Testing Commands

### Check Running Containers

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### Verify Model Discovery (Router Mode)

```bash
curl http://[HOST_SERVER_IP]/v1/models
```

*Expected:* JSON listing `"id": "qwen4-35b-a3b"` with the LoRA path and `context_length`.

### Verify LiteLLM Health

```bash
curl -s http://[HOST_SERVER_IP]/health/liveliness
```

*Expected:* `"I'm alive!"`

### End-to-End Chat Test via LiteLLM

```bash
curl http://[HOST_SERVER_IP]/v1/chat/completions \
  -H "Authorization: Bearer M4ft3tyvmab1ybmyx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "rx580/qwen4-35b-a3b",
    "messages": [{"role": "user", "content": "Say hello in one sentence."}]
  }'
```

---

## 4. Debugging & Troubleshooting

### Stream Live Logs & Token Speeds

```bash
docker logs -f llama-rx580
docker logs --tail 60 llama-rx580
docker logs -f litellm-proxy
```

### Check Container Mounts (if LoRA or Model is "No such file or directory")

```bash
ls -la /mnt/AI_Pool/loras/
docker exec llama-rx580 ls -la /loras
```

*Fix:* If the file exists on TrueNAS but not inside the container, **Stop/Down** and **Deploy** the stack in Dockge (a simple Restart does not always pick up new ZFS dataset mounts).

### Check Idle Unload / RAM Usage

```bash
docker stats --no-stream llama-rx580
```

After `RX580_IDLE_SECONDS` of inactivity, logs should show `server is entering sleeping state` and RAM usage should drop near zero.

### Common Errors & Fixes

* **Out of Memory (OOM) on RX 580:** Lower `--moe-cache-mib` from `2048` to `1024`, or increase `RX580_CPU_MOE` (e.g., from `28` to `32`) in `.env` to offload more experts to system RAM.
* **Context Window Exceeded (`400 Bad Request`):** Increase `RX580_CTX_SIZE` in `.env` (minimum `16384`, recommended `32768` for OpenClaw) and match `contextWindow` in OpenClaw's `openclaw.json`.
* **Timeout during OpenClaw cold start:** Ensure `request_timeout: 900` is set in LiteLLM `config.yaml` and `timeoutSeconds: 600` is set in OpenClaw.