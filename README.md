# Orthodox Life Audio Bible

**80 books · 1,364 chapters · 36,601 verses · 81 hours 20 minutes**

[Browse all chapters](BOOKS.md) · [Listen to Genesis 1](https://cdn.orthodox.life/audio/tts/bible/v1/GEN.1/83f0e549333b-0f2c0d2e49af.mp3) · [Psalm 151](https://cdn.orthodox.life/audio/tts/bible/v1/PSA.151/ca0e54458db5-b6e2b0d65e06.mp3) · [John 1](https://cdn.orthodox.life/audio/tts/bible/v1/JHN.1/91f4b4ab69c3-30120f558cb7.mp3)

Download **[Listen.html](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/Listen.html)** and open it in a browser to stream all 80 books. Choose a chapter and press Play. The reader highlights each word as it is spoken. Select any word to start there, or use the [streaming playlist](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/Stream.m3u) in a media player.

## Offline downloads

Each ZIP works on its own. Extract it, then open the numbered HTML file to read along or the M3U playlist to play the audio. Keep the MP3 and Transcripts folders beside them.

| Download | Books | Chapters | Listening time | Size |
| --- | ---: | ---: | ---: | ---: |
| [Genesis to Deuteronomy](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/01-Genesis-to-Deuteronomy.zip) | 5 | 187 | 13 h 43 min | 794 MB |
| [Joshua to Nehemiah](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/02-Joshua-to-Nehemiah.zip) | 11 | 239 | 17 h 41 min | 1.02 GB |
| [Job to Song of Songs](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/03-Job-to-Song-of-Songs.zip) | 5 | 244 | 7 h 58 min | 461 MB |
| [Isaiah to Malachi](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/04-Isaiah-to-Malachi.zip) | 17 | 250 | 14 h 01 min | 811 MB |
| [Tobit to 4 Maccabees](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/05-Tobit-to-4-Maccabees.zip) | 15 | 184 | 12 h 27 min | 721 MB |
| [Matthew to Revelation](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/06-Matthew-to-Revelation.zip) | 27 | 260 | 15 h 31 min | 898 MB |

For one continuous library, extract all six ZIPs into the same folder and merge their MP3 and Transcripts folders. Save the [full offline reader](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/Offline.html) and [full playlist](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/Offline.m3u) in that folder. Open Offline.html to start listening. The MP3s occupy 4.68 GB.

## Text and narration

The Old Testament uses the Brenton Septuagint with Septuagint Psalm numbering, including Psalm 151. Ezra ends at chapter 10 and Nehemiah is a separate book. Proverbs 30 and the New Testament use the World English Bible. The recordings use an AI-generated English voice from Inworld TTS-2. Each chapter is a mono MP3 at 48 kHz and 128 kbps.

## Manifests and transcripts

[Download the complete data ZIP](https://github.com/Orthodox-Life/audio-bible/releases/download/v1.0.0/Transcripts.zip) or browse the files below. The [release](https://github.com/Orthodox-Life/audio-bible/releases/tag/v1.0.0) holds the recordings. A Git clone includes the readers, playlists, transcripts and indexes.

| File | Contents |
| --- | --- |
| [chapters.csv](chapters.csv) | One row per chapter in reading order, with its ZIP, local paths, streaming URL, duration and SHA-256 hashes. |
| [bible-manifest.json](bible-manifest.json) | Original version 3 manifest with the voice, translation, source and audio hashes, sizes and object keys. Prefix each key with `https://cdn.orthodox.life/` to get its streaming URL. |
| [audio.json](audio.json) | Compact playback index with compressed word positions used by the Orthodox Life reader. |
| [Transcripts](Transcripts) | One JSON file per chapter with verse text and timing for 921,350 words. See [Genesis 1](Transcripts/GEN.1.words.json). |
| [Downloads.sha256](Downloads.sha256) · [SHA256SUMS](SHA256SUMS) | SHA-256 checksums for the release downloads and individual MP3s, respectively. |

For each word, `startMs` and `endMs` measure milliseconds from the beginning of the chapter. The text range starts at `start` and ends just before `end`, measured in UTF-16 code units within the verse. In JavaScript, use `verse.text.slice(word.start, word.end)`.

## Download all recordings from a terminal

From the root of a clone, use the GitHub CLI and unzip to populate the MP3 folder. This leaves the transcripts already in the checkout in place.

```sh
gh release download v1.0.0 --repo Orthodox-Life/audio-bible --pattern '0*.zip'
for archive in 0*.zip; do
  unzip -n "$archive" 'MP3/*'
done
shasum -a 256 -c SHA256SUMS
```
