# DocFlip

**A free, private file converter that runs entirely in your browser.**
Your files never leave your device: nothing is uploaded, there are no accounts, no limits and no ads.

👉 **Use it here: https://docflip.netlify.app**

It works on phones and computers, can be installed as an app, and keeps working offline after your first visit. It was built to run well even on a phone with 2 GB of memory.

## What it converts

| From | To |
|---|---|
| Word (.docx), PDF, Text (.txt), Rich Text (.rtf), OpenDocument (.odt), Web page (.html), ePub | Any of the others (PDF can't be read back from pictures) |
| PDF | JPG or PNG, one picture per page |
| JPG, PNG, WebP, GIF, SVG | JPG, PNG, WebP, or one combined PDF |
| Excel (.xlsx, .xls, .ods), CSV | Excel (.xlsx) or CSV |
| Any files | One zip file |
| Zip | The files inside |

Word to PDF keeps your spacing, indents, blank lines, fonts, bold and italics. Other document conversions keep text, headings, lists, bold, italics and pictures.

**Not supported:** scanned PDFs (pictures of pages have no text to pull out), old `.doc` files, HEIC photos, video and audio.

## How it works

Everything is one HTML page (`index.html`). Conversion libraries load from cdnjs only when a conversion needs them:

- [jsPDF](https://github.com/parallax/jsPDF) for making PDFs
- [PDF.js](https://github.com/mozilla/pdf.js) for reading PDFs
- [JSZip](https://github.com/Stuk/jszip) for Word, OpenDocument, ePub and zip files
- [SheetJS](https://github.com/SheetJS/sheetjs) for spreadsheets

`sw.js` saves the page and libraries so it works offline, and `manifest.json` makes it installable.

## Run it yourself

Put the files on any static web host (it's set up for Netlify), or open `index.html` in a browser. Offline mode and installing need the page to be served over HTTPS.

## License

MIT — free to use, change and share. See [LICENSE](LICENSE).
