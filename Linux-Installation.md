# Linux Installation

## Linux installation

`run.sh` does **not** create an environment or install dependencies. It activates an existing `venv/` or `.venv/` in the repository folder and then starts `qwen_gui.py`. Install Python, the correct PyTorch build for your hardware, and the project requirements first.

### 1. Install system prerequisites

Use Python **3.10 or newer** (Python 3.11 or 3.12 recommended), `python3-venv`, `pip`, and standard build/runtime libraries. On Ubuntu/Debian, a starting point is:

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git libxcb-cursor0
```

`libxcb-cursor0` is needed by Qt on some Linux distributions; package names differ on Fedora, Arch and other distributions. Use your distribution's package manager for the equivalent packages.

### 2. Get the project and create a virtual environment

Clone the repository, or use the directory where you extracted its ZIP. Run these commands from the project root (the directory containing `qwen_gui.py` and `run.sh`):

```bash
git clone https://github.com/Sonic1SVK/Starfield-Voice-Cloner.git
cd Starfield-Voice-Cloner
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
```

Keep using this activated `.venv` for the PyTorch and project package installation. If you close the terminal, activate it again before running manual `pip` or `python` commands. The `./run.sh` launcher activates `.venv` itself, so after setup you can also launch it from a terminal in the project directory without manually activating first.

### 3. Install PyTorch for the GPU (or CPU) **before** project requirements

`requirements.txt` intentionally does not list PyTorch. Install the build matching your GPU and driver **before** installing the requirements; otherwise pip may replace your CUDA/ROCm build with an incompatible package.

#### NVIDIA CUDA

Use the command shown by [PyTorch's installation selector](https://pytorch.org/get-started/locally/) for your Linux, Python and CUDA version. For example, the project has documented this wheel command:

```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu126
```

CUDA wheel versions evolve; if this command no longer matches the current PyTorch release or your driver, copy the current Linux/Pip/CUDA command from pytorch.org instead.

#### AMD Radeon ROCm

First check that your exact GPU and Linux distribution are supported by the ROCm/PyTorch release you intend to install. Use AMD's current compatibility matrix and installation instructions. The following are example ROCm 7.2 commands from the project documentation; versions and package availability may change:

```bash
# Option A: AMD's ROCm wheel repository (example ROCm 7.2 package versions)
pip install torch==2.10.0 torchvision==0.25.0 torchaudio==2.10.0 \
  -f https://repo.radeon.com/rocm/manylinux/rocm-rel-7.2/

# Option B: PyTorch ROCm index (use the ROCm version supported by your system)
# If you installed Option A successfully, do not install Option B on top of it.
# pip install torch torchaudio --index-url https://download.pytorch.org/whl/rocm7.2
```

RDNA2 cards such as RX 6700 XT/6750 XT/6700 and some RX 6000 models may not be listed as official ROCm targets. The GUI's **AMD ROCm override** has **Auto** and explicit target choices. Auto detection works on Linux; for a `gfx1031` card it tries `10.3.1` and then `10.3.0`, verifying whether the GPU can actually run a test kernel. Stock ROCm wheels may work with a different value than a custom runtime. An override cannot add kernels absent from the installed PyTorch/ROCm build.

Make sure your Linux user can access the AMD compute device. On Ubuntu/Debian, if those groups exist, add the user and then log out and back in:

```bash
sudo usermod -aG video,render "$USER"
```

Check that `/dev/kfd` exists. Consult the ROCm installation guide for your distribution if the device or permissions are missing.

#### CPU-only PyTorch

For machines without a supported GPU, install PyTorch's CPU build:

```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
```

CPU generation is supported but substantially slower than GPU generation, especially with PyTorch float32.

### 4. Install this project's Python packages

Choose **one** requirements file:

```bash
# Full PyTorch install: enables PyTorch generation and modes A, B and C
pip install -r requirements.txt

# OR, lightweight llama-server GUI dependencies: modes A and B-clone only; no PyTorch/Qwen package
# Use this only when you intend to use llama-server and do not need mode C or to create a VoiceDesign sample.
# pip install -r requirements-llama.txt
```

The full `requirements.txt` includes the GUI, audio processing, faster-whisper and `qwen-tts`, but deliberately does not install torch. The lightweight `requirements-llama.txt` omits `qwen-tts` and torch because the llama-server engine handles Base-model clone requests. Linux can start the GUI with `run.sh`; however, the repository's managed llama.cpp downloader is Windows-specific, so on Linux use the PyTorch engine unless you have independently configured a compatible llama-server endpoint/setup.

### 6. GPU-aware launcher (`launcher.sh`)

The repository includes `launcher.sh` as an alternative to `run.sh`. It auto-detects your GPU type and applies the appropriate environment configuration before starting the GUI:

| Detected GPU | What it does |
|---|---|
| **NVIDIA** (via `nvidia-smi`) | Proceeds with CUDA; no extra env vars needed. |
| **AMD** (`/dev/kfd` or `lspci` shows AMD/Radeon) | Sets `HSA_OVERRIDE_GFX_VERSION=10.3.0` for RDNA2 compatibility (RX 6000 series / gfx103x). |
| **Unknown** | Proceeds without GPU-specific overrides; the GUI's ROCm override can still be adjusted manually. |

After detection, `launcher.sh` checks for a `.venv/` virtual environment and creates one with `/usr/bin/python3.12` if it does not exist (note: this is a hardcoded Python 3.12 path). It then activates the venv and starts `qwen_gui.py`.

```bash
./launcher.sh
```

This launcher is convenient for systems where you want automatic GPU detection without configuring environment variables manually. For full control, use `run.sh` and set `TTS_HSA` or other variables as described in the [Environment variables](#environment-variables) section above.

### Linux installation checklist

Before reporting a problem, activate the environment and check that Python can import the packages and that PyTorch sees the GPU:

```bash
source .venv/bin/activate
python -c "import PySide6, librosa, soundfile, faster_whisper; print('GUI/audio dependencies OK')"
python -c "import torch; print('torch:', torch.__version__, 'HIP:', torch.version.hip, 'CUDA:', torch.version.cuda, 'GPU available:', torch.cuda.is_available())"
./run.sh
```

For NVIDIA, `torch.cuda.is_available()` should be `True` when the driver and CUDA wheel are compatible. For AMD ROCm, `torch.version.hip` should not be `None` and `torch.cuda.is_available()` should be `True`; PyTorch uses the `torch.cuda` API for ROCm too. In the GUI, use **Test GPU** and leave the ROCm override on **Auto** initially.
