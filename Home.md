# Starfield Voice Cloner Wiki

## Features

- **Three voice modes:** clone a reference WAV; design a new voice from a description and clone it; or use a preset speaker with the emotion of each line taken from the CK `FACE` column.
- **Per-mod output:** the scope is `<Plugin>/<VOICE TYPE>`, derived from `FULL PATH`. Manifests, progress and output are kept per scope, so mods that share a `VOICE TYPE` or filename do not overwrite each other.
- **Reference sample picker:** choose a folder of WAVs; the GUI ranks clean samples around 6–12 seconds, transcribes a candidate with faster-whisper, and lets you listen, edit its transcript or choose another. References and settings are saved per `VOICE TYPE`.
- **Emotion references:** optional reference WAVs named for emotion/FACE values can be used in clone mode.
- **Progress and monitoring:** line counts, ETA, logs, CPU/RAM, per-worker activity, GPU and VRAM information.
- **Audio validation:** final 32 kHz mono WAVs include padding and loudness adjustment; silent or broken files are removed and retried.
- **English and Slovak GUI.**

## Output layout

```text
work/<Plugin>/<VOICE TYPE>/                 raw generated WAVs, manifest.json, report.txt (git-ignored)
output/Sound/Voice/<Plugin>/<VOICE TYPE>/    final 32 kHz mono WAVs
```

Example: `output/Sound/Voice/Amber Personal quest.esm/NPCFJaedaHuang/00924DDD.wav` corresponds to a CK path like `Data\Sound\Voice\Amber Personal quest.esm\NPCFJaedaHuang\00924DDD.wem`. Rows without a usable `FULL PATH` are placed under `_no_plugin`. Converting WAVs to the game's final audio format or packaging the mod is not done by this tool.

The GUI state file `gui_state.json` stores reference audio, transcripts, voice mode and settings per `VOICE TYPE`; settings for that character are shared across plugins using the same voice type.

## Voice modes

| Mode | Model | What it does |
|---|---|---|
| **A — Clone from reference WAV** | `Qwen/Qwen3-TTS-12Hz-1.7B-Base` | Clones a voice from a reference sample and its transcript. |
| **B — Design a new voice** | `…-1.7B-VoiceDesign` → `…-1.7B-Base` | Creates a reference sample from a voice description, then clones the dialogue like mode A. |
| **C — Preset speaker + CK emotions** | `…-1.7B-CustomVoice` | Uses a built-in speaker and creates a per-line emotion instruction from CK `FACE`. |

**Mode A — emotion samples (optional).** Put emotion WAVs in the selected reference folder with names such as `veryangry.wav`, `angry.wav`, `sad.wav`, `serious.wav`, `grateful.wav` or `tired.wav`. Matching ignores case, and the most specific match wins (`veryangry.wav` before `angry.wav`). Unmatched lines use the default reference. The GUI transcribes emotion samples with Whisper before generation.

**Mode B — voice designer.** Choose Gender, Age, Timbre and Personality/cadence. The GUI builds an editable English voice description. The sample text is also editable and is pre-filled with an expressive question, pause and exclamation. **Generate Voice Sample** creates `design_sample.wav`, makes it the reference and associates the sample text with it. Listen and regenerate if needed, then press **Start**. Generating this sample requires PyTorch. If a sample WAV already exists, you can select it and use llama-server for the clone step.

**Mode C — preset speakers.** Available speakers: `Ryan`, `Aiden`, `Vivian`, `Serena`, `Dylan`, `Eric`, `Ono_Anna`, `Sohee`, `Uncle_Fu`. Ryan and Aiden are native English speakers; other speakers produce English with an accent. The 16 mapped CK values are `Neutral, Serious, Stern, Thinking, Surprised, Grateful, Worried, SinisterSmile, Somber, Sad, VeryAngry, Tired, Happy, Fear, Disgust, Puzzled`. Lines without `FACE` use Neutral. Enable **Add SCRIPT NOTES to the instruction** to append notes as an acting direction. Mode C requires PyTorch.
