# Slovenský návod

GUI je dostupné **v slovenčine aj angličtine**; jazyk zmeníš v prepínači **Jazyk / Language** v hornej lište.

---

## 1. Hlasové režimy

- **A — Klon z referenčného WAV:** použije tvoju nahrávku (`.wav`, ideálne 5–15 sekúnd čistej reči) a jej presný textový prepis; voliteľne možno pridať emočné vzorky podľa CK `FACE` (napr. `Happy`, `Angry`, `Sad`).
- **B — Nový hlas (VoiceDesign):** vytvorí ukážku hlasu z textového popisu (napr. *"young confident woman, warm voice"*) a použije ju na klonovanie všetkých replík.
- **C — Vstavaný hlas:** vyberieš predpripraveného speakera (`Serena`, `Aiden`, `Ryan` atď.) a emóciu riadkov určuje CK `FACE` (prípadne aj `SCRIPT NOTES`).

---

## 2. Inštalácia a spustenie

### Windows
1. Spusti **`INSTALL.bat`** a vyber svoj engine:
   - **NVIDIA GPU (CUDA)** — nainštaluje PyTorch CUDA + všetky režimy **A, B aj C**.
   - **AMD RX 6000 (RDNA2)** — použi prenosný archív **`StarfieldVoiceCloner-Windows-RDNA2.7z`** s *TheRock ROCm* runtime (alebo `start_rocm_rdna2.bat`), podporuje všetky režimy **A, B aj C**.
   - **llama-server (Vulkan / CUDA / CPU)** — funguje bez Pythonu a PyTorchu na ľubovoľnej GPU (vrátane Intel Arc a starších kariet) v režimoch **A** a **B-klon**.
2. Spusti **`run.bat`** (alebo **`start_rocm_rdna2.bat`**). Pri režime `llama-server` sa server spustí automaticky po stlačení **Štart**.

### Linux
Použi Python 3.10+ (odporúčaný 3.11 alebo 3.12) a systémové balíky `python3-venv`, `python3-pip`, `libxcb-cursor0`:

```bash
cd Starfield-Voice-Cloner
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
# Najprv nainštaluj PyTorch pre NVIDIA CUDA, AMD ROCm alebo CPU.
pip install -r requirements.txt
./run.sh
```

*(Ak chceš iba GUI a režimy A / B-klon cez externý `llama-server` bez PyTorchu, použi `pip install -r requirements-llama.txt`.)*

---

## 3. Pracovný postup v GUI a hromadné spracovanie

1. **Načítanie dialógov z Creation Kitu:**
   - **Jeden súbor (`Prehľadať…`):** Vyber exportovaný `.txt` / `.tsv` súbor z CK (alebo označ viacero súborov naraz cez `Ctrl+A`).
   - **Celý priečinok (`Priečinok…`):** Vyber priečinok so všetkými exportami pre danú postavu (napr. 30+ questových súborov) — aplikácia ich automaticky zlúči.
2. **Výber pluginu a postavy:**
   - V poli **Mod / plugin** zvoľ konkrétny `.esm`/`.esp` súbor alebo **`[Všetky pluginy v dávke]`**, ktoré automaticky spracuje všetky pluginy (napr. `Starfield.esm`, `SFBGS001.esm`…) postupne jeden po druhom na jedno kliknutie.
   - V poli **Postava** vyber `VoiceType` (napr. `NPCFSarahMorgan`).
3. **Výkon (GPU / VRAM):**
   - Pri dedikovanej GPU (8–12 GB VRAM) odporúčame režim **Čisto GPU (bez CPU workera)** a **Batch GPU: 8 až 10** (pri 12 GB VRAM ako RX 6700 XT drží `Batch GPU = 8–10` spotrebu bezpečne okolo 80 % VRAM).
   - Pri AMD RX 6700 XT / 6750 XT na Windowse ponechaj **AMD ROCm override: `10.3.1`**.
4. **Spustenie a prerušenie:**
   - Stlač **▶ Štart**. Ak dávku zastavíš cez **■ Stop**, všetky už vygenerované repliky zostanú uložené a pri ďalšom spustení program plynule pokračuje od miesta, kde skončil.

---

## 4. Priamy export herných súborov (`.wem` a `.ffxanim` vo Windowse)

Po vygenerovaní a normalizácii zvuku na **32 kHz mono** dokáže aplikácia vo Windowse automaticky vytvoriť hotové herné súbory pre Starfield:

1. **Cesty k nástrojom (tlačidlo *Zistiť automaticky*):**
   - **Starfield Data / priečinok modu v MO2:** Cieľový koreňový priečinok (napr. `ModOrganizer\mods\MojMod` alebo `Starfield\Data`), kam sa uloží štruktúra `Sound\Voice\<Plugin>\<VoiceType>\`.
   - **`WwiseConsole.exe`:** Audiokinetic Wwise 2021.1.x CLI na prevod do `.wem` cez oficiálny Starfield preset `Voice Conversion`.
   - **`CreationKit.exe`:** Slúži na nájdenie nástrojov `Tools\LipGenerator\LipGenerator.exe` a `Tools\FaceFXfxc.exe`.
2. **Cieľová platforma (`PC / Xbox / PS5`):**
   - **`PC (Windows)`** (`Windows`) — štandardný Wwise Vorbis `.wem` pre PC.
   - **`Xbox Series X|S`** (`XboxCreation`) — konzolový Wwise profil pre Xbox.
   - **`PlayStation 5`** (`PS5Creation`) — konzolový Wwise profil pre PS5.
3. **Metóda lip-syncu:**
   - **`LipGenerator + ffxc` (Odporúčané / predvolené):** Vygeneruje `.animset` súbory cez `LipGenerator.exe` a skompiluje `.ffxanim` **paralelne na všetkých jadrách CPU** cez `ffxc.exe` bez otvárania celého Creation Kitu.
   - **Tvár (`Auto / Žena / Muž`):** Podľa `VoiceType` automaticky zvolí `StarfieldHumanFemale.facefx` alebo `StarfieldHumanMale.facefx`.
