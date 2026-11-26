# All-in-One Converter

A free, browser-based file converter that turns images and documents into PDFs — and PDFs back into images and editable documents — without uploading your files to any server. Everything runs locally in your browser.

## What it does

**Convert to PDF**
- Image → PDF (multiple images in one PDF)
- JPG → PDF
- Excel → PDF
- Word → PDF
- PowerPoint → PDF

**Convert from PDF**
- PDF → JPG / images
- PDF → Word
- PDF → Excel
- PDF → PowerPoint

**Output controls**
- Page size: A4, Letter or A3
- Orientation: portrait or landscape
- Image quality: Low / Medium / High
- Adjustable margins

## Features

- 100% client-side — your files never leave your device
- Drag-and-drop upload with image previews
- Progress indicators and clear error/success messages
- Dark mode support
- No sign-up, no installation, no file-size juggling between websites

## Tech stack

- HTML5
- CSS3 (Tailwind CSS)
- Vanilla JavaScript

## How to run

1. Clone this repository:
   ```bash
   git clone https://github.com/ApnaShashank/ALL-in-ONE-Converter.git
   ```
2. Open `index.html` in any modern browser — or serve the folder with a local server:
   ```bash
   npx serve .
   ```
3. Pick a converter from the sidebar, drop your file in, and download the result.

## Project structure

```
├── index.html   # Page layout and all converter sections
├── script.js    # Conversion logic for every tool
├── styles.css   # Custom styles on top of Tailwind
└── README.md
```

## Author

**Shashank Gupta** — [GitHub](https://github.com/ApnaShashank) · [Portfolio](https://shashankqoder.vercel.app)
