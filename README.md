# Felix's Pearl Bay

A Chinese reading and writing story game for a child who already speaks Mandarin: 144 ten-minute lessons, 24 weekly quizzes and 6 monthly reviews. It runs in the browser, installs to the Home Screen and works offline.

- `index.html`: the whole game, no build step needed to run it
- `course.json`: lessons, stories, quizzes and pinyin
- `strokes.json`: stroke order for the 432 characters taught
- `voice/`: recordings, one file per week, with a `.json` index of byte ranges
- `voice/syl.*`: every Mandarin syllable used, read by a native speaker
- `sw.js`: offline support

Progress, family recordings and the child's name stay on the device. Nothing is sent anywhere.

## Credits

Characters and words: [Audio-CMN](https://github.com/hugolpz/audio-cmn/) (CC BY-SA 4.0, 2015), Chen Wang, Yue Tan, Nicolas Vion, Hugo Pierre Lopez. The clips were trimmed, set to one volume and packed into `voice/`; those clips stay under CC BY-SA 4.0. Chinese story voice: Matcha-TTS by icefall, trained on the Baker Chinese voice dataset, for non-commercial use only. English voice: Kokoro text-to-speech (Apache 2.0). Stroke player: Hanzi Writer (MIT). Stroke data: Make Me a Hanzi, Arphic Public License (`strokes-license.txt`). Fonts: Baloo 2 and Lexend (SIL Open Font License, see `fonts/`).
