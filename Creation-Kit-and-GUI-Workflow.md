# Creation Kit & GUI Workflow

## Creation Kit workflow

1. Export dialogue from the Creation Kit as a tab-separated file. Required columns are `VOICE TYPE`, `FILENAME` and `RESPONSE TEXT`.
2. When present, `FULL PATH` determines the plugin folder; `FACE` provides emotion; `SCRIPT NOTES` provides an optional acting direction. Default export encoding is Windows-1252; change it with `SVC_EXPORT_ENCODING` if needed.
3. Name the file so it contains `export_ck` or `DialogueExport` (any extension, such as `.txt`, `.xt` or `.tsv`). Put it in Downloads, Documents, Desktop or next to the scripts, or use **Browse…**. Press **Rescan** to search again.
4. For modes A and B, prepare reference audio. Extract the relevant voice archive (`Starfield - Voices*.ba2`, under `sound\voice\<plugin>\<voice type>`) with an archive tool, convert `.wem` files to `.wav` with an audio tool such as vgmstream, then select the folder or WAV in the GUI. Mode C does not need reference audio.

## Using the GUI

1. Select the CK export. Select **Mod / plugin** and **Character (VOICE TYPE)**; the number beside each item is its line count. Both lists are searchable.
2. Choose voice mode A, B or C and configure its reference, voice design or preset speaker.
3. Choose a **Performance** engine and settings. For llama-server, select Auto/Vulkan/CUDA if needed. The first server start downloads llama.cpp and the model into `tts_backend/`.
4. Press **Start**. For llama-server modes, the GUI automatically starts/prepares the server if it is not running and continues when ready; no separate terminal launch is required. You may use the GUI's **Start server** button to start it in advance.
5. The GUI displays total, completed, finalised and remaining lines; progress, ETA, CPU/RAM/GPU/VRAM, worker status and logs. After generation it validates and finalises the audio.
6. Use **Open output** to open the final WAV folder. **Regenerate everything** deletes generated WAVs for the selected plugin/character scope and starts that scope again.

## GPU and performance settings

### Engines

| GUI option | Behaviour |
|---|---|
| **PyTorch GPU only** | Default PyTorch configuration: one GPU worker, batch 4 and no CPU worker. |
| **llama-server — GPU** | Uses llama.cpp and the Base GGUF model; choose Vulkan or CUDA backend. No PyTorch required for modes A/B-clone. |
| **llama-server — GPU + CPU hybrid** | GPU server plus a separate CPU-only server on port 8081. Uses additional system RAM; useful only if the CPU has spare capacity. |
| **llama-server — CPU only** | CPU-only llama-server; slower than GPU but does not require PyTorch or a GPU. |

The GUI measures completed runs and records results in `benchmarks.csv`. After runs with more than one engine, it may suggest which engine was faster on that computer. Treat benchmark rates as hardware/workload-specific, not universal promises.

PyTorch precision options are `auto`, `float16`, `bfloat16` and `float32`. `auto` tests float16 and falls back to float32 if the GPU cannot use it or output is invalid. Float32 can use substantially more VRAM. Lower GPU workers or batch size if memory is insufficient. **Test GPU** requires PyTorch.

### AMD ROCm override (`HSA_OVERRIDE_GFX_VERSION`)

Start with **Auto**. It preserves an override provided by the environment/launcher; on Linux it detects RDNA2 targets and verifies candidate values. The GUI also offers `No override`, `10.3.0`, `10.3.1`, `10.3.2` and `10.3.4`. These select kernel targets only; they do not add kernels missing from the installed ROCm/PyTorch runtime. Use **Test GPU** and the generation log to check support.

### RX 6700 XT: ROCm vs Vulkan example

A run on an RX 6700 XT reported 40.4 lines/min with PyTorch/ROCm/GPU and 15.1 lines/min with llama-server/Vulkan for a 526-line set. This is a measurement from one computer and workload, not a general guarantee. RX 6000 Windows users can try the [TheRock ROCm runtime](https://github.com/sebastianmechno-sys/vllm-rocm-windows-rdna2) and compare results on their system.

## Output and saved files

```text
work/<Plugin>/<VOICE TYPE>/                 raw WAVs, manifest.json, report.txt
output/Sound/Voice/<Plugin>/<VOICE TYPE>/    final 32 kHz mono WAVs
voices/                                      optional reference/design WAVs
hf-cache/                                    Hugging Face model cache
tts_backend/                                 downloaded llama.cpp/model files and server logs
gui_state.json                               GUI settings and per-VOICE TYPE state
benchmarks.csv                               measured engine performance
```

Rows without a usable `FULL PATH` are stored under `_no_plugin`. Old `vystup_<VT>` and `FINAL_<VT>` folders are not used; move wanted WAVs into the current `work/<Plugin>/<VOICE TYPE>/` layout if you need to reuse them.


## Direct Game File Export (`.wem` & `.ffxanim` on Windows)

In **v1.1.0+**, Windows users can optionally convert finalized 32 kHz mono WAV dialogue files directly into Starfield-ready game assets at the end of a batch run:

1. **Tool Paths (Auto-detected):**
   - **Starfield Data / MO2 mod folder:** Destination root where `Sound\Voice\<Plugin>\<VoiceType>\` will be written (leave empty to write only to `output\`).
   - **`WwiseConsole.exe`:** Audiokinetic Wwise 2021.1.x CLI used for WAV -> `.wem` conversion via Starfield's official `Voice Conversion` preset.
   - **`CreationKit.exe`:** Starfield Creation Kit used for `.ffxanim` lip-sync generation.
2. **Target Platform (`PC / Xbox / PS5`):**
   - **`PC (Windows)`** (`Windows`) — standard Wwise Vorbis `.wem` for PC.
   - **`Xbox Series X|S`** (`XboxCreation`) — Xbox console Wwise conversion profile.
   - **`PlayStation 5`** (`PS5Creation`) — PS5 console Wwise conversion profile.
3. **Lip-Sync Method:**
   - **`Auto (CK, then LipGenerator)`** — runs `CreationKit.exe -GenerateLips:<Plugin>` for custom plugins and automatically uses multi-threaded `LipGenerator.exe + ffxc.exe` across all CPU cores for base-game `Starfield.esm` or any remaining lines.
