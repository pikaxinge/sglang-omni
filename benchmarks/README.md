# Benchmarks

## benchmark_tts_speed.py

Benchmark online serving latency and throughput for TTS models via the `/v1/audio/speech` HTTP API.

Requires a running `sglang-omni` server. Supports two input modes:

- **Voice cloning** with a seed-tts-eval `meta.lst` testset (`--testset`)
- **Plain text** prompts (`--prompts`)

Metrics reported: latency (mean/median/p95/p99), real-time factor (RTF), audio duration, and throughput (req/s).

```bash
# Launch the server
sglang-omni serve --model-path fishaudio/s2-pro --port 8000

# Benchmark with text prompts
python -m benchmarks.benchmark_tts_speed \
    --model fishaudio/s2-pro --port 8000 \
    --prompts "Hello world" "How are you"

# Benchmark with voice cloning testset
python -m benchmarks.benchmark_tts_speed \
    --model fishaudio/s2-pro --port 8000 \
    --testset /path/to/meta.lst --max-samples 20
```

See `python -m benchmarks.benchmark_tts_speed --help` for all options (concurrency, request rate, warmup, etc.).
