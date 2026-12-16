![Mastering Engine](MasteringCoverCode.jpeg)

markdown
# Mastering Engine

Browser-based audio mastering chain using the Web Audio API.

Process a mix with target-specific settings (Streaming, Club, Vinyl, Warm) including high-pass, shelves, presence, air, compression, stereo width, makeup gain and limiting.

## Features

- Target-based mastering presets
- Full Web Audio processing chain
- Offline rendering with measured makeup gain
- Stereo width control (mid/side)
- Optional parametric EQ bands
- Audio analysis (peak, RMS, crest factor)
- Demo buffer generator

## Targets

| Target     | Use case              | RMS target | Ceiling |
|------------|-----------------------|------------|---------|
| Streaming  | Spotify, Apple Music  | -15 dB     | -1 dB   |
| Club       | Loud systems          | -11.5 dB   | -0.3 dB |
| Vinyl      | Vinyl cutting         | -16 dB     | -2 dB   |
| Warm       | Vocals & acoustic     | -16.5 dB   | -1.5 dB |

## Usage

```js
import { decodeAudioFile, renderMaster, TARGETS } from "./mastering";

const buffer = await decodeAudioFile(file);
const target = TARGETS.find(t => t.id === "streaming");

const result = await renderMaster(buffer, target, (step) => {
  console.log(step);
});

console.log(result.stats); // peakDb, rmsDb, etc.
// result.buffer → AudioBuffer prêt à exporter
API

renderMaster(buffer, target, onStep?, options?)

Returns:

js
{
  buffer,      // AudioBuffer masterisé
  stats,       // Analyse du résultat
  gainDb,      // Gain de rattrapage appliqué
  sourceStats  // Analyse du fichier source
}
License 
MIT
