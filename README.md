# it's a(door)able — Personal Edition

A personal adaptation of [Nicky Case's *it's a(door)able*](https://github.com/ncase/door), a short HTML5 canvas puzzle game released under CC0.

## About

Guide the character to the key and door in each of three timed levels. The completed paths form “I ♥ U”; the game then rewinds and replays the run before showing a personal message.

This edition keeps the original level, timing, rewind, and replay mechanics. It adds a configurable default message, generates shareable links from the current site address, handles malformed message hashes safely, and updates the ending screen and Chinese-language metadata. A zero-distance collision edge case is also guarded against.

## Personalizing the message

Edit the `CONFIG` object at the top of `js/game.js`:

- `defaultMessage`: message shown when the URL has no valid message hash.
- `showMessageEditor`: controls whether the ending screen offers the message editor for visitors without a message hash.
- `maxMessageLength`: maximum number of characters accepted by the editor.

The message is stored in the URL fragment using a reversible XOR 1 transformation to obscure it. This is not encryption and should not be used for sensitive information.

## Running locally

This is a static site and does not require a build step. From the project directory, start a local web server:

```sh
python -m http.server 8000
```

Then open <http://localhost:8000> in a desktop browser. Serve the files over HTTP rather than opening `index.html` directly so the browser can load the audio assets correctly.

## Credits and licensing

The original game was designed and developed by [Nicky Case](https://ncase.me/). The source code and artwork are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Audio assets retain their original licenses. The jazz track is licensed CC-BY-NC and is for non-commercial use; sound effects are licensed CC-BY or CC0 as indicated below.

- Jazz Music: [Newgrounds](http://www.newgrounds.com/audio/listen/522444) (CC-BY-NC; non-commercial)
- SFX Error: [Autistic Lucario](http://freesound.org/people/Autistic%20Lucario/sounds/142608/) (CC-BY)
- SFX Step: [Phil25](http://freesound.org/people/Phil25/sounds/208103/) (CC0)
- SFX Ding: [Aiwha](http://freesound.org/people/Aiwha/sounds/196106/) (CC-BY)
- SFX Rewind: [kasa90](http://freesound.org/people/kasa90/sounds/174363/) (CC0)
- SFX Unlock: [keweldog](http://freesound.org/people/keweldog/sounds/181140/) (CC0)
