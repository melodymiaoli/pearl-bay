# Felix's Pearl Bay

A Chinese reading and writing story game for a child who already speaks Mandarin: 144 ten-minute lessons, 24 weekly quizzes and 6 monthly reviews. It runs in the browser, installs to the Home Screen and works offline.

- `index.html`: the whole game, no build step needed to run it
- `course.json`: lessons, stories, quizzes and pinyin
- `strokes.json`: stroke order for the 432 characters taught
- `voice/`: recordings, one file per week, with a `.json` index of byte ranges
- `sw.js`: offline support

Progress and the child's name stay on the device. Nothing is sent anywhere.

## Credits

Voice: Kokoro text-to-speech (Apache 2.0). Stroke player: Hanzi Writer (MIT). Stroke data: Make Me a Hanzi, Arphic Public License (`strokes-license.txt`). Fonts: Baloo 2 and Lexend (SIL Open Font License, see `fonts/`).
