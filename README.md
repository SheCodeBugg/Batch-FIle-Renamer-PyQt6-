# Batch File Renamer

A desktop app that renames a group of files at once. Pick the files, type a prefix, and it renames them in order: `beach_1.png`, `beach_2.png`, and so on.

![The app partway through renaming a set of files](docs/screenshot.png)

## Features

- Rename many files in one click, keeping each file's extension
- Before and after lists, plus a progress bar
- Renaming runs in a background thread, so the window stays responsive

## Built with

Python, PyQt5, Qt Designer

## Run it

```bash
pip install -r requirements.txt
python rprename.py
```

## Known limitation

The app doesn't check whether a new name is already taken. On macOS and Linux, a file that already has that name in the folder is overwritten, so try it on copies first.

## Credit

Based on Real Python's tutorial [Build a Bulk File Rename Tool With Python and PyQt](https://realpython.com/bulk-file-rename-tool-python/).
