# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

`floodscripts` is an early-stage personal scripts project. The README describes it as "a great script" that "still needs a little work." No scripts have been added yet — the repository currently contains only placeholder text files and project scaffolding.

## Project Structure

- `floodie/` — subdirectory, currently empty (`hui.txt` is a blank placeholder)
- `kh bhii.txt` — blank placeholder file at the root
- `wow.wow` — small text file ("did I say wow?")
- `.gitignore` — Python-focused, covering `__pycache__`, `.pyc`, virtualenvs, build artifacts, and test coverage output

## Expected Language / Stack

The `.gitignore` is configured for **Python** (pip, virtualenv, PyInstaller, Django, Sphinx, PyBuilder patterns), so new scripts should be written in Python unless there is an explicit reason not to.

## Development Commands

No build system, test runner, or package manifest exists yet. When scripts are added:

- Run a script directly: `python <script>.py`
- Install dependencies (once a `requirements.txt` exists): `pip install -r requirements.txt`
