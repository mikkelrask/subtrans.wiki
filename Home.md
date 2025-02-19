# Subtitle Translator Examples

This page provides concrete examples of how to use the different tools in the subtitle translator project.

## Single File Translation

If you have a single `.srt` file that you want to translate:

**Linux/MacOS:**
```bash
python src/translator.py "/mnt/media/movies/Manhattan Tower (1932)/Manhattan Tower.en.srt"
```

**Windows:**
```bash
python src\translator.py "C:\Users\mikkelrask\Movies\Manhattan Tower (1932)\Manhattan Tower.en.srt"
```

This will:
1. Load the English subtitle file
2. Translate it to Danish
3. Create a Danish translation with `.da.srt` extension in the same directory

## Batch Translation

To translate all English subtitles in your movie collection:

**Linux/MacOS:**
```bash
python src/batch_translator.py "/mnt/media/movies"
```

**Windows:**
```bash
python src\batch_translator.py "C:\Users\mikkelrask\Movies"
```

Example output:
```
Found 42 subtitle files
Need to process 15 files (skipping 27 already translated)

Processing file 1/15: .../Manhattan Tower (1932)/Manhattan Tower.en.srt
[.../Manhattan Tower (1932)/Manhattan Tower.en.srt] Translating subtitle 1/248...
[.../Manhattan Tower (1932)/Manhattan Tower.en.srt] Translating subtitle 2/248...
...
Translation completed! Saved to: .../Manhattan Tower (1932)/Manhattan Tower.da.srt

Processing file 2/15: ...
```

To force processing of all files, even if they've been processed before:

**Linux/MacOS:**
```bash
python src/batch_translator.py "/mnt/media/movies" --force
```

**Windows:**
```bash
python src\batch_translator.py "C:\Users\mikkelrask\Movies" --force
```

## Subtitle Extraction

To extract subtitles from a movie file:

**Linux/MacOS:**
```bash
python src/subtitle_extractor.py "/mnt/media/movies/Manhattan Tower (1932)/Manhattan Tower.mp4"
```

**Windows:**
```bash
python src\subtitle_extractor.py "C:\Users\mikkelrask\Movies\Manhattan Tower (1932)\Manhattan Tower.mp4"
```

Example output:
```
Available subtitle streams for Manhattan Tower.mp4:
[0] Language: eng | Title: Main | Flags: default
[1] Language: eng | Title: Commentary
[2] Language: eng | Title: SDH
[3] Language: eng | Flags: forced

Select subtitle stream to extract (number): 0
Extracted subtitles to: .../Manhattan Tower (1932)/Manhattan Tower.en.srt
```

To automatically select a specific stream (e.g., the first one) and translate it:

**Linux/MacOS:**
```bash
python src/subtitle_extractor.py "/mnt/media/movies/Manhattan Tower (1932)/Manhattan Tower.mp4" --auto-select 0 --translate
```

**Windows:**
```bash
python src\subtitle_extractor.py "C:\Users\mikkelrask\Movies\Manhattan Tower (1932)\Manhattan Tower.mp4" --auto-select 0 --translate
```

This will:
1. Extract the first subtitle stream
2. Save it as an .en.srt file
3. Immediately translate it to Danish
4. Save the translation as a .da.srt file

## Tips

- The batch translator looks for `.en.srt` files to identify English subtitles
- It skips any file that already has a corresponding `.da.srt` translation
- The extractor will add `.streamX` to the filename if a file already exists
- Use `--translate` with the extractor to immediately translate after extraction
- Use `--force` with batch translation to reprocess already translated files
- On Windows, you can use either forward slashes (/) or backslashes (\\) in paths
- Paths with spaces need to be enclosed in quotes on both operating systems](https://github.com/mikkelrask/subtrans/wiki)