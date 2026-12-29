# FormReady

**Try it: https://getformready.github.io/**

A free website that gets exam form files ready to upload: photo, signature and certificates, each in the right format and KB size.

It supports the JEE Main 2027 limits, taken from NTA's information bulletin, and custom limits for any other exam.

## How it works

- **No upload:** files are processed in the browser and are not sent to a server.
- **Size fitting:** a binary search finds the best JPG quality under the limit. If that isn't enough, the image is made smaller.
- **Signature clean-up:** evens out shadows and turns the paper white.
- **PDFs:** combines photos of pages into one PDF, or compresses an existing one.
- **Accessible:** works in light and dark mode, and respects the reduced motion setting.

## Built with

HTML, CSS and JavaScript in a single file, with no framework or build step. [PDF.js](https://mozilla.github.io/pdf.js/) reads existing PDFs, and the font is Mukta from Google Fonts.

## Run it on your computer

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Note

FormReady is an independent student project. It isn't connected to NTA or any exam body. Always check the limits shown on the official upload page.
