# Tizemi & Kovaru: voices

[Türkçe](README.md)

**[Try it in your browser: type a sentence and they say it](https://cayatur.github.io/Tizemi-Kovaru-Ses/?en)**

Speaking and singing voices for the characters Tizemi and Kovaru. No recordings and no trained model: the sound is synthesised from scratch in code (glottal pulse, formant filters, noise).

- **Tizemi**: bright and quick, with a small upward break at the end of a sentence.
- **Kovaru**: low and calm, slightly breathy, with a faint octave below.

## Use

`motor.mjs` is a single file with no dependencies. It runs in the browser and in Node.

```js
import { writeFileSync } from 'node:fs';
import { konus, soyle, wav } from './motor.mjs';

writeFileSync('selam.wav', wav(konus('Merhaba, ben Tizemi!', 'tizemi', 'neseli')));
// singing: [syllable, MIDI note, beats]
writeFileSync('sarki.wav', wav(soyle([['ge', 57, 1], ['ce', 60, 1], ['bi', 59, 1], ['zim', 57, 2]], 'kovaru', 100)));
```

Styles: `normal`, `neseli` (cheerful), `sakin` (calm), `coskulu` (excited), `uzgun` (sad), `fisilti` (whisper).

## Limits

Turkish only. It sounds like a character, not like a human, and some words may not be clear on first listen, especially in long sentences. A speech recogniser was used only to measure clarity while tuning; it plays no part in making the sound.

## Files

- `motor.mjs`: the voice engine
- `sesler/`: ready samples, with their texts in `metadata.csv`
- `index.html`: the demo page (open locally with `npx serve .`)

The voices are also on [Hugging Face](https://huggingface.co/CaYatur/Tizemi-Kovaru). Make songs with them in [Hece](https://cayatur.github.io/Hece/).

## License

Code: MIT. Voices and voice settings: CC BY 4.0, "Tizemi & Kovaru, Çağan Turgut". Drawings: CC BY 4.0. Geist font: [OFL](assets/OFL-Geist.txt). See [LICENSE.md](LICENSE.md).
