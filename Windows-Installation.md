# Windows Installation & Portable Binaries

## Standalone Binaries (No Python Required)

Pre-built standalone packages are available on the **[Releases page](../../releases/latest)**:

**Security Check:** [🛡️ VirusTotal Scan — Clean (0 detections)](https://www.virustotal.com/gui/url/cd57b4c9a9d34f970389c955818c76e1bd785ae1e95d1e6375596295f33b015b/detection)

- **Windows (`x64` — `llama-server` edition):** `StarfieldVoiceCloner-Windows-x64.zip` — extract the entire folder and run `StarfieldVoiceCloner.exe` (supports Voice Modes **A** and **B-clone** via Vulkan/CUDA/CPU).
- **Linux (`x64` — `llama-server` edition):** `StarfieldVoiceCloner-Linux-x64.tar.gz` — extract and run `./StarfieldVoiceCloner/StarfieldVoiceCloner`.
- **Windows AMD Radeon RX 6000 / RDNA2 (`x64` — Experimental Portable ROCm Build):** [`StarfieldVoiceCloner-Windows-RDNA2.7z`](https://github.com) (629 MB) — extract with **7-Zip** and run **`Launch_RDNA2.bat`**. Bundles prebuilt TheRock ROCm 7.x PyTorch and `rocblas` (`gfx1031`) kernels with `HSA_OVERRIDE_GFX_VERSION=10.3.1` for the entire RX 6000 series (RX 6600 – RX 6950 XT) without requiring a system-wide ROCm/Python installation.

> **Performance & Edition Notes:**
> - **`llama-server` builds** work out of the box on almost any GPU/CPU, but inference is slower (~15 lines/min) and excludes Voice Mode **C** and **VoiceDesign** sample generation.
> - **Full PyTorch ROCm / CUDA (or the Experimental RDNA2 Portable Build on RX 6000):** Runs roughly **2.5–3× faster** (~40+ lines/min on RX 6700 XT) and unlocks all voice modes (**A**, **B**, and **C**).

## Windows installation

### Recommended: `INSTALL.bat`

1. Install 64-bit **Python 3.10–3.13** from [python.org](https://www.python.org/downloads/). During setup, tick **Add python.exe to PATH**. Choice 4 needs Python 3.12.
2. Download the repository ZIP and extract the **whole project folder**, or clone the repository. Keep the scripts together.
3. Double-click **`INSTALL.bat`**. It creates `venv_svc`, installs the lightweight `requirements-llama.txt` packages and displays the engine choices:

   | Choice | Setup | Modes/features |
   |---|---|---|
   | **1 — AMD or NVIDIA (recommended first try)** | llama-server dependencies only; downloads llama.cpp and the model on first use | A and B-clone; Vulkan on AMD/NVIDIA or CUDA on NVIDIA |
   | **2 — NVIDIA** | Adds PyTorch CUDA and Qwen3-TTS to `venv_svc` | A, B and C; VoiceDesign sample |
   | **3 — AMD RX 6000 / RDNA2** | Uses the external TheRock ROCm runtime and this project's dependencies | A, B and C; VoiceDesign sample |
   | **4 — AMD RX 7000 / RX 9000** | AMD ROCm PyTorch wheels in `venv_rocm`; Python 3.12 | A, B and C; VoiceDesign sample |

4. When installation finishes, double-click **`run.bat`** to open the GUI. `INSTALL.bat` saves the choice to `engine.txt`; run it again to change engines.
5. Select the CK export, plugin, character and voice mode. Press **Start**. For llama-server modes, the GUI starts/prepares the server automatically if it is not running and continues when it is ready. You do not need to launch a server in a separate terminal.

The **Start server** button in the GUI is optional, for starting the backend in advance. `START_TTS_SERVER.bat` is an optional utility that starts only the Windows server without opening the GUI.

### AMD RX 6000 / RDNA2 on Windows

> **Experimental Portable Build (No Installation Needed):** You can download the pre-packaged **`StarfieldVoiceCloner-Windows-RDNA2.7z`** (629 MB) from the **[Releases page](../../releases/latest)**, extract it with **7-Zip**, and run **`Launch_RDNA2.bat`** directly — without running `INSTALL.bat` or needing 25 GB of temporary space on `C:`.

The RX 6000 PyTorch route uses [vllm-rocm-windows-rdna2](https://github.com/sebastianmechno-sys/vllm-rocm-windows-rdna2) and its TheRock ROCm runtime. Installer choice 3 downloads and runs its installer. The corresponding manual installer command is:

```bat
INSTALL.bat -SkipModel
```

`-SkipModel` skips that project's LLM model, which this voice cloner does not use. The runtime installer downloads several GB, requires administrator approval and may need roughly 25 GB of temporary free space on `C:` even if the runtime is installed elsewhere. Follow the runtime project's README for current requirements. `start_rocm_rdna2.bat` looks for `C:\TheRock`, `D:\ROCmStack\TheRock` or `THEROCK_ROOT`, sets the runtime paths and starts the GUI with the runtime's Python. `run.bat` delegates to this launcher when choice 3 is selected.

### AMD RX 7000 / RX 9000 on Windows

Choose **4** in `INSTALL.bat`. It requires Python 3.12 and installs AMD's official ROCm PyTorch wheels into `venv_rocm`. Supported cards, wheel names and URLs can change; consult AMD's current [Windows PyTorch/ROCm instructions](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/install/installrad/windows/install-pytorch.html) if installation fails. The installer installs the project requirements with `--upgrade-strategy only-if-needed` to avoid replacing the AMD PyTorch build.

### NVIDIA manual PyTorch installation

The automatic installer is recommended. For a manual setup, install a CUDA-compatible PyTorch build first and then the project requirements. Example; check pytorch.org for the current CUDA wheel command:

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu126
pip install -r requirements.txt
python qwen_gui.py
```

## Building the Windows executable

`build_exe.bat` is a **build script**, not a Python installer or normal launcher. First run `INSTALL.bat`, then run `build_exe.bat`. It uses `_env.bat` to find the selected Python, installs PyInstaller and creates an **onedir** build:

```text
dist/StarfieldVoiceCloner/StarfieldVoiceCloner.exe
```

Keep the entire `dist/StarfieldVoiceCloner/` directory together; this is not a standalone single-file executable. The build excludes PyTorch and `qwen-tts`, so it is the llama-server edition: modes A and B-clone work, but mode C, **Test GPU** and creating a new VoiceDesign sample require the regular Python installation with PyTorch. A VoiceDesign WAV created earlier can still be selected for B-clone. The build script copies `README.md` and `LICENSE` into the output directory.
