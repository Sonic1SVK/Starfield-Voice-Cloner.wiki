# Slovenský návod

## Slovenčina

GUI je dostupné **v slovenčine aj angličtine**; jazyk zmeníš v prepínači **Jazyk/Language**.

- **A — Klon z referenčného WAV:** použije nahrávku a jej prepis; voliteľne možno pridať emočné vzorky podľa `FACE`.
- **B — Nový hlas:** vytvorí ukážku z popisu hlasu a použije ju na klonovanie replík.
- **C — Vstavaný hlas:** vyberieš speakera a emóciu riadkov určuje CK `FACE`; možno pridať aj `SCRIPT NOTES`.

Na Windowse spusti `INSTALL.bat`, vyber engine a potom `run.bat`. Na Linuxe priprav Python prostredie podľa návodu vyššie a spusti `./run.sh`. V oboch prípadoch sa otvorí GUI; pri režime llama-server sa server automaticky spustí po stlačení **Štart**, ak ešte nebeží. Netreba ho samostatne štartovať z konzoly. Vyber CK export, plugin, postavu a hlasový režim, potom stlač **Štart**. Výsledné WAV súbory nájdeš v `output/Sound/Voice/<Plugin>/<VOICE TYPE>/`.

### Linux: stručný postup

Použi Python 3.10+ (odporúčame 3.11 alebo 3.12), nainštaluj systémové balíky `python3-venv`, `python3-pip` a prípadne `libxcb-cursor0`. Z koreňového priečinka projektu vytvor virtuálne prostredie, najprv nainštaluj PyTorch podľa svojej GPU a potom závislosti projektu:

```bash
cd Starfield-Voice-Cloner
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
# Najprv nainštaluj PyTorch pre NVIDIA CUDA, AMD ROCm alebo CPU; príkazy sú v návode vyššie.
pip install -r requirements.txt
./run.sh
```

Ak chceš iba GUI a režimy A/B-klon cez vlastný/externý llama-server bez PyTorchu, namiesto plných requirements môžeš použiť `pip install -r requirements-llama.txt`. `run.sh` aktivuje existujúci `.venv` alebo `venv`, neinštaluje ho. Pri AMD ROCm over `/dev/kfd`, členstvo v skupinách `video`/`render` a použi **AMD ROCm override: Auto**; testuje sa cez **Otestovať GPU**.

### Vytvorenie `.exe`

`build_exe.bat` cez **PyInstaller** zostaví Windows aplikáciu z Python prostredia pripraveného cez `INSTALL.bat`. Výsledkom je celý priečinok `dist/StarfieldVoiceCloner/`, nie jeden samostatný `.exe` súbor. Build neobsahuje PyTorch ani `qwen-tts`; podporuje llama-server klonovanie v režimoch A a B-klon, ale nie režim C ani vytvorenie novej VoiceDesign vzorky.

### RX 6700 XT: ROCm a Vulkan

V jednom meraní bolo nameraných 40,4 replík/min pri PyTorch/ROCm/GPU a 15,1 replík/min pri llama-server/Vulkan. Je to výsledok konkrétneho počítača; výkon sa môže líšiť. Používatelia RX 6000 na Windowse môžu skúsiť [TheRock ROCm runtime](https://github.com/sebastianmechno-sys/vllm-rocm-windows-rdna2).
