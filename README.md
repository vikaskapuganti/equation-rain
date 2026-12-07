# Equation Rain

A small browser maths game for students. Sums fall down a chalkboard; type the answer and press Enter before they hit the ground. Miss three and the game is over.

![Equation Rain gameplay](screenshot.jpg)

## Features

- Three modes: Easy (+ and -), Medium (+, - and ×), Hard (+, -, × and ÷)
- Gets faster every 8 correct answers
- Best score per mode saved in the browser
- Answers are always whole numbers, never negative
- Works on phones (number keyboard opens automatically)
- Esc pauses; the game also pauses when you switch tabs

## How to run

It is one HTML file with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

Then go to http://localhost:8765.

## Live

Add the GitHub Pages link here once Pages is turned on for this repo.

## Built with

Plain HTML, CSS and JavaScript. Font: Patrick Hand from Google Fonts.
