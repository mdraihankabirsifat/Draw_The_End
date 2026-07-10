# Air Draw

Air Draw is a single-file web app that lets you draw in the air with hand gestures and a webcam. It uses MediaPipe Hands to track your hand, then renders strokes on an HTML canvas with color, brush size, eraser, undo, clear, and PNG export controls.

## Features

- Webcam-based hand tracking with MediaPipe Hands
- Gesture drawing on a canvas
- Color palette and brush size control
- Eraser mode
- Undo, clear, and save-as-PNG actions
- Keyboard shortcuts for faster use

## Controls

- `E` toggles the eraser
- `Ctrl+Z` undoes the last stroke
- `X` clears the canvas
- `Ctrl+S` saves the current drawing as a PNG

## Running The App

This project does not require a build step. Open `index.html` in a browser, allow camera access, and start drawing.

Because the app loads MediaPipe from a CDN, an internet connection is required the first time it loads those assets.

## Project Structure

- `index.html` - the full app, including markup, styles, and logic

## Notes

- A webcam is required for hand tracking.
- The app is designed to run directly in the browser.