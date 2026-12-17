# MP3-Greek-ARLXX

Bible audio dataset in MP3 format with Greek narration for the **Accord Rahlfs Septuagint (ARLXX)** — verse-level, word-level, and lexeme-level audio.

## Dataset Overview

- **Text:** Accord Rahlfs Septuagint (ARLXX; based on Rahlfs 1935), including the deuterocanonical/apocryphal books of the LXX
- **Language / Voice:** Greek (`el-GR-NestorasNeural`)
- **Coverage:** 54 books, 1,136 chapters, 28,861 verses
- **Audio:** 1,202,843 MP3 files: 28,861 verse audio files (`ARLXX_<b>_<c>_<v>.mp3`), plus 586,991 word audio files (`ARLXX_<b>_<c>_<v>_<word_id>.mp3`) and 586,991 lexeme audio files (`lex_ARLXX_...`) — one word/lexeme pair for every word position in the text
- **Archives:** 214 `.zip` files (~13.68 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter with:

```text
<book>_<chapter>/ARLXX_<book>_<chapter>_<verse>.mp3
<book>_<chapter>/ARLXX_<book>_<chapter>_<verse>_<word_id>.mp3
<book>_<chapter>/lex_ARLXX_<book>_<chapter>_<verse>_<word_id>.mp3
```

For example, Genesis 1 is stored as:

```text
1_1/ARLXX_1_1_1.mp3
1_1/ARLXX_1_1_1_<word_id>.mp3
1_1/lex_ARLXX_1_1_1_<word_id>.mp3
```

Zip filenames pair the LXX book numbers with the book names, followed by the chapter range when a book is split, e.g. `01_Genesis_44-48.zip`, `19_Psalms_1-44.zip`, `87_Sirach.zip`.

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Scripts:**
  - Verse audio: [`build_audio_greek_edge.py`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio_greek_edge.py)
  - Word & lexeme audio: [`build_audio_lxx_greek_word_edge.py`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio_lxx_greek_word_edge.py)
- **Speech Model:** Microsoft Edge TTS (`edge-tts`), voice `el-GR-NestorasNeural`
- **Encoding:** `edge-tts` streams MP3 audio directly; each verse/word/lexeme is written as its own `.mp3` file
- **Source Text:** Plain verse text with markup tags stripped, and the `Word` and `Lexeme` columns of the LXX morphology table; unique words/lexemes are synthesized once into a cache and copied to each target position. Polytonic Greek is normalized to monotonic before synthesis (with archaic-letter fallbacks) so the voice reads words out rather than spelling them letter-by-letter

## License

<a href="https://github.com/accordbible/MP3-Greek-ARLXX">MP3-Greek-ARLXX</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
