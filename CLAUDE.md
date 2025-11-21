# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Environment Setup
- `make dev` or `poetry install` - Install dependencies using Poetry
- `poetry shell` - Activate virtual environment

### Testing
- `make tests` or `python -m pytest -vv` - Run all tests with verbose output
- `make coverage` or `coverage run -m pytest -vv tests && coverage html && python -m http.server -d htmlcov` - Run tests with coverage report and serve HTML report

### Code Quality
- `make check` - Run MyPy type checking
- `make format` - Format code using isort and black
- `isort src` - Sort imports
- `black src` - Format code with Black

### Debugging
- `make debug` - Start debugger with debugpy on port 5678

### Building & Publishing
- `poetry build` - Build package
- `make publish` or `poetry publish --build` - Publish to PyPI

## Architecture Overview

`epy` is a CLI-based TUI (Terminal User Interface) ebook reader with support for multiple formats (EPUB, MOBI, AZW3, FB2) and web content.

### Core Components

**Entry Point**: `src/epy_reader/__main__.py:main()`
- Handles CLI argument parsing via `cli.find_file()`
- Starts curses-based TUI reader via `reader.start_reading()`
- Supports content dumping mode

**Reader Engine**: `src/epy_reader/reader.py`
- Main TUI interface using curses library
- Handles keyboard navigation and display logic
- Integrates with ebook backends for content retrieval
- Manages reading state and bookmarks

**Ebook Backends**: `src/epy_reader/ebooks/`
- `base.py` - Abstract `Ebook` class defining common interface
- `epub.py` - EPUB/EPUB3 support using `ebooklib`
- `mobi.py`, `azw.py` - Kindle format support using KindleUnpack tools
- `fictionbook.py` - FB2 format support
- `url.py` - Web content reading capability

**Models & Data Structures**: `src/epy_reader/models.py`
- Core dataclasses for `BookMetadata`, `ReadingState`, `TocEntry`, etc.
- Defines navigation and text structure types

**Text Processing**: `src/epy_reader/parser.py`
- HTML parsing and content extraction
- Text structure analysis and formatting

**Configuration**: `src/epy_reader/config.py`
- JSON-based configuration management
- Stores user preferences, themes, and reading options

### External Integrations

**Text-to-Speech**: `src/epy_reader/speakers/`
- Pluggable TTS engine architecture
- Support for mimic, pico2wave, and gTTS+mpv
- Abstract base class for adding new engines

**Dictionary Support**: External integration with `sdcv`, `dict`, or `wkdict` command-line tools

### Third-Party Tools

**KindleUnpack**: `src/epy_reader/tools/KindleUnpack/`
- Integrated third-party library for processing Kindle formats
- Extracts content, metadata, and structure from MOBI/AZW files

### Development Notes

- Uses Poetry for dependency management with in-project virtualenvs
- Type checking with MyPy (excludes tools/ directory)
- Code formatting with Black (line-length: 100) and isort
- Supports Python 3.8+ with Windows-curses for cross-platform compatibility
- Package structure follows standard Python layout with `src/epy_reader/`
- Tests are in `tests/` directory using pytest framework
- Configuration stored in `~/.config/epy/configuration.json` or `~/.epy/configuration.json`