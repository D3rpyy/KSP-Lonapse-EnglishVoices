# Lonapse - English Voices

English voices for [Lonapse](https://github.com/D3rpyy/KSP-Lonapse), the radio chatter mod for KSP 1.12.

Out of the box your kerbals speak loñapsE, the Kerbal language, with English subtitles. Install this pack and they
speak the subtitle text in English instead, still with that Kerbal pitch. Mission Control, the crew and the launch
countdown all switch over.

The pack is separate because the two voice models are about 155 MB, more than the rest of Lonapse put together.
Players who are happy with loñapsE don't have to download them.

## Install

**CKAN.** Install `Lonapse - English Voices`. CKAN installs Lonapse along with it if you don't have it yet.

**By hand.**

1. Install [Lonapse](https://github.com/D3rpyy/KSP-Lonapse/releases) 1.1.0 or newer.
2. Download `LonapseEnglishVoices-<version>.zip` from the [releases page](https://github.com/D3rpyy/KSP-Lonapse-EnglishVoices/releases).
3. Copy its `GameData` folder into your KSP folder. You end up with `GameData/Lonapse` and `GameData/LonapseEnglishVoices` next to each other.

The pack has its own folder on purpose, so updating Lonapse by replacing `GameData/Lonapse` keeps the English voices.

## Using it

The first time you open a save with the pack installed, Lonapse switches English on by itself and tells you so.
You can switch back any time with **Speak English instead of loñapsE** in the General tab of the Lonapse settings,
and Lonapse remembers that choice. If you remove the pack, the kerbals go back to loñapsE until it's installed again.

English mode runs on Windows and Linux, the same as the rest of the runtime voice. There's no runtime voice on macOS.

## Bugs and questions

Please report them in the [Lonapse repo](https://github.com/D3rpyy/KSP-Lonapse/issues) or on the
[forum thread](https://forum.kerbalspaceprogram.com/topic/232071-lonapse-dynamic-radio-chatter-for-crew-and-probes/).
Lines starting with `[Lonapse]` in `KSP.log` help a lot.

## What's in it

| File | Voice | Used for | Licence |
|---|---|---|---|
| `PluginData/voices/en_US-libritts-high.onnx(.json)` | [libritts high](https://huggingface.co/rhasspy/piper-voices/tree/v1.0.0/en/en_US/libritts/high) | male crew (speaker 410), Mission Control (speaker 400) | CC BY 4.0 |
| `PluginData/voices/en_US-ljspeech-high.onnx(.json)` | [ljspeech high](https://huggingface.co/rhasspy/piper-voices/tree/v1.0.0/en/en_US/ljspeech/high) | female crew | public domain |

Both come from [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) v1.0.0. I changed them in one way.
The weights are quantized to int8 and the decoder is kept at float32, which brings them to about 60 percent of the
original size. The `.onnx.json` files are unchanged.

| File | sha256 |
|---|---|
| `en_US-libritts-high.onnx` | `353d587a9caf9e81d71c278e651113928fb362ba82ad3bb3ff4883111732c3bb` |
| `en_US-ljspeech-high.onnx` | `8e282de7b60f26bc5224ff0b4d6e25332e49af33f4da3563547a38ee24c17319` |

## Credits and licences

`en_US-libritts-high` is trained on LibriTTS by Heiga Zen, Viet Dang, Rob Clark, Yu Zhang, Ron J. Weiss, Ye Jia,
Zhifeng Chen and Yonghui Wu ([openslr.org/60](https://www.openslr.org/60/)), licensed under CC BY 4.0.
`en_US-ljspeech-high` is trained on the [LJ Speech Dataset](https://keithito.com/LJ-Speech-Dataset/) by Keith Ito
and Linda Johnson, which is public domain. Both models are by Michael Hansen (rhasspy/piper-voices).

The licence texts and model cards ship in `GameData/LonapseEnglishVoices/LICENSES`. This repo's own files are
CC BY 4.0, see `LICENSE`.

## How a release is made

The voices are built in the Lonapse repo, which pins the sha256 of every original and every shipped file. This repo
only holds what belongs to the pack itself.

- `README.md` and `GameData/LonapseEnglishVoices/LonapseEnglishVoices.version` go into the zip.
- `LONAPSE_REF` names the Lonapse tag or commit whose `fetch_runtime.sh` and `pack_english.sh` build the release.
- `.github/workflows/release.yml` does the build.

To release, bump the version in the `.version` file, add a `CHANGELOG.md` entry, then publish a GitHub release
tagged `vX.Y.Z`. The workflow checks out Lonapse at `LONAPSE_REF`, builds and checks the voices, and attaches
`LonapseEnglishVoices-X.Y.Z.zip` as the only file on the release.

A new release is only needed when the voices change. A normal Lonapse update doesn't touch this pack.

Locally, with both repos next to each other:

```
cd KSP-Lonapse
./fetch_runtime.sh
./pack_english.sh 1.0.0 ../KSP-Lonapse-EnglishVoices
```
