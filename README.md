# Emoji Encoder / Decoder

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-brightgreen)
![HTML](https://img.shields.io/badge/Language-HTML5-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

Convert any text into a unique emoji sequence and decode it back — instant, lossless round-trip encoding that runs entirely in the browser. Zero dependencies, no build step.

**[Live Demo](https://thesajidalam.github.io/Emoji-Encoder-Decoder)**

## Features

- **Encode** text → emoji sequence (Base64-backed mapping for lossless round-trips)
- **Decode** emoji sequence → original text
- Instant results as you type
- Copy-to-clipboard with "Copied!" toast feedback
- Swap button to flip input ↔ output
- Clear, paste-from-clipboard, live emoji preview panel
- Character count & size ratio display
- Keyboard shortcut: `Ctrl/Cmd + Enter` to convert
- Error handling with clear messages
- Responsive dark UI, keyboard accessible
- Single file, zero dependencies, works offline

## How It Works

Text is first Base64-encoded, then each Base64 character (A-Z, a-z, 0-9, +, /, =) is mapped to a unique emoji. Decoding reverses the process. This guarantees every encode → decode round-trip is perfect.

## Usage

1. Open the [live demo](https://thesajidalam.github.io/Emoji-Encoder-Decoder) or `index.html` locally.
2. Type or paste text in the left panel — the emoji result appears instantly.
3. Use **⇄** to swap and decode an emoji sequence back to text.
4. Click **Copy** to copy the result to your clipboard.

## Tech Stack

- HTML5
- CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (no frameworks)

## Author

**[@thesajidalam](https://github.com/thesajidalam)**
