# Command Line, Environment & Troubleshooting

## Command line

```bash
# Clone from a reference WAV (mode A / B-clone)
python generate_voice.py export_ck.txt --voice-type NPCFAndreja --plugin "My Mod.esm" \
  --mode clone --ref-wav sample.wav --ref-text "Exact transcript."

# Clone with optional emotion references
python generate_voice.py export_ck.txt --voice-type NPCFAndreja --plugin "My Mod.esm" \
  --mode clone --ref-wav sample.wav --ref-text "Exact transcript." --emotion-refs refs.json

# Preset speaker + CK emotions (mode C; PyTorch required)
python generate_voice.py export_ck.txt --voice-type NPCFAndreja --plugin "My Mod.esm" \
  --mode custom --speaker Ryan

# Create a VoiceDesign sample (PyTorch required)
python generate_voice.py --design-sample sample.wav \
  --design-instruct "Female voice, in their thirties, with a natural timbre and calm delivery." \
  --design-text "Wait... really? Fine!"

# Validate/finalise
python finalize_audio.py export_ck.txt --voice-type NPCFAndreja --plugin "My Mod.esm"
```

Use `--help` for all options. `--plugin` can be omitted when a `VOICE TYPE` occurs in only one plugin. Both scripts accept `--manifest work/<Plugin>/<VOICE TYPE>/manifest.json` (used by the GUI).

## Environment variables

| Variable | Meaning | Default |
|---|---|---|
| `TTS_ENGINE` | Set to `llama` to use llama-server generation. | unset |
| `TTS_API_URL` | llama-server speech endpoint. | `http://127.0.0.1:8080/v1/audio/speech` |
| `TTS_API_URL_CPU` | Optional CPU server endpoint for hybrid mode. | unset |
| `TTS_GPU_WORKERS` / `TTS_CPU_WORKERS` | Worker counts; in llama-server mode, parallel request counts. | `0` / `2` |
| `TTS_GPU_BATCH` / `TTS_CPU_BATCH` | Lines generated per batch. | `1` / `1` |
| `TTS_GPU_THREADS` / `TTS_CPU_THREADS` | CPU threads per worker. | `2` / `6` |
| `TTS_DTYPE` | GPU precision: `auto`, `float16`, `bfloat16`, `float32`. | `auto` |
| `TTS_HSA` | ROCm override: `auto`, `none`, `10.3.0`, `10.3.1`, `10.3.2`, `10.3.4`. | `auto` |
| `TTS_GPU_INDEX` | GPU index. | `0` |
| `TTS_USE_NOTES` | `1` appends `SCRIPT NOTES` to CustomVoice instructions. | `0` |
| `SVC_GFX` | Force detected GPU target, e.g. `gfx1031`. | unset |
| `SVC_DATA_DIR` | Base folder for work/output/state. | project folder (or executable folder when frozen) |
| `SVC_EXPORT_ENCODING` | CK export encoding. | `cp1252` |
| `HF_HOME` | Hugging Face cache. | `<project>/hf-cache` |
| `THEROCK_ROOT` | Optional external TheRock runtime path. | auto-detected standard paths |

## Troubleshooting

- **Linux: `./run.sh` says no virtual environment found:** create `.venv` or `venv` in the project folder, install dependencies, and try again. `run.sh` activates an existing environment; it does not create one.
- **AMD PyTorch cannot see the GPU:** verify this is a ROCm PyTorch build, not CUDA. On Linux check `/dev/kfd` and `video`/`render` groups; use **Test GPU**.
- **HIP / invalid device function:** the ROCm runtime may not contain kernels for the GPU/override. Try **Auto** or another supported target.
- **Out of GPU memory:** reduce GPU workers or batch size and watch VRAM; try llama-server if available.
- **llama-server appears to use CPU:** try the other backend, restart the server and inspect `tts_backend/server.log`.
- **Mode C or VoiceDesign sample unavailable:** these need PyTorch. The PyInstaller executable intentionally does not include it.
- **Whisper transcription fails:** install `faster-whisper`; the first `base.en` transcription downloads a model and requires internet access.
- **TheRock runtime not found:** install it separately or set `THEROCK_ROOT`; use `start_rocm_rdna2.bat`.
- **Executable build fails:** run `INSTALL.bat` first and check that `_env.bat` finds the selected Python environment.
- **Old `vystup_*` / `FINAL_*` folders:** current versions use `work/<Plugin>/<VOICE TYPE>/` and `output/Sound/Voice/<Plugin>/<VOICE TYPE>/`.


## VRAM Protection & Low-VRAM GPUs (iGPU / Older Cards)

- **Built-in VRAM Guard:** If a GPU does not have enough free VRAM (such as 1–2 GB integrated Vega/Intel graphics), the GUI safely refuses to load Whisper or Qwen3-TTS into GPU memory instead of crashing the application.
- **Recommended VRAM:** Use a GPU with at least **4–6 GB VRAM** (e.g., **AMD RX 580 8 GB** or **Vega 56/64** using the `llama-server` Vulkan build, or **RX 6600–6950 XT** using the RDNA2 ROCm build). On 1–2 GB iGPUs, switch the engine to **CPU**.
