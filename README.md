# Markdown Academy

A beginner-friendly Windows desktop app for learning Markdown (`.md`) through short lessons, hands-on practice, and quick quizzes.

## Download for Windows

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20.exe-0078D4?logo=windows&logoColor=white)](https://github.com/hamadahbasudan/How-To-Use-.md/releases)

The button opens the latest GitHub Release, where `MarkdownAcademy.exe` will be available. **Replace `YOUR-USERNAME` in this link with your GitHub username** after creating the repository.

> The `.exe` is not included in this source-code download. GitHub Actions can build it and attach it to a Release when you publish a version tag; see [Publishing a downloadable EXE](#publishing-a-downloadable-exe).

## Features

- **Guided lessons** covering Markdown basics, headings, text formatting, lists, links, images, code blocks, quotes, tables, and README files.
- **Practice editor** where you can write Markdown and see a text-based preview update as you type.
- **Open and save `.md` files** from your computer.
- **Quick quiz** with explanations to reinforce what you have learned.
- **Offline use** after the app has been built.

## Sections

- **Lessons** — choose a topic from the lesson list and read an example.
- **Editor & Preview** — experiment with Markdown syntax and see the preview update.
- **Quick Quiz** — answer multiple-choice questions and review the explanations.

## Requirements

To run the source code:

- Windows
- Python 3.10 or newer recommended
- Tkinter (usually included with the standard Windows Python installer)

To build a standalone `.exe`:

- An internet connection for the first build, so the build script can install PyInstaller.

## Build the Windows executable locally

1. Install Python from [python.org](https://www.python.org/downloads/windows/).
2. During installation, enable **Add Python to PATH**.
3. Download or clone this repository.
4. Open the project folder.
5. Double-click `BUILD_EXE_ON_WINDOWS.bat`.
6. When the build finishes, find `MarkdownAcademy.exe` in the `dist` folder.

You can also run the build commands from Command Prompt in the project folder:

```bat
py -m pip install --upgrade pip
py -m pip install pyinstaller
py -m PyInstaller --noconfirm --clean --onefile --windowed --name MarkdownAcademy main.py
```


## Current limitations

- The preview is a lightweight learning preview for common Markdown syntax. It is not a complete implementation of the Markdown specification.
- The app currently includes a small starter set of lessons and quiz questions.
- Images and links are shown as readable text in the preview; they are not loaded or opened from inside the preview.

## Contributing

Suggestions, bug reports, and contributions are welcome. A useful contribution could be a new lesson, a quiz question, an accessibility improvement, or a feature enhancement.

When proposing a change, please describe what it does and include steps to test it.

## License

No license has been specified yet. Add a license before allowing others to reuse, modify, or distribute this project under defined terms.
