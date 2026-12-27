# pdf-rafi

A lightweight, client-side PDF page swapper and cutter. Delete unwanted pages from one PDF and drop selected pages from a second PDF directly into their exact spots—all inside your browser with no file uploads.

## Features
- **Two-Click Page Swapping:** Click a page in Document 1, then click a page in Document 2 to replace it.
- **Cut or Copy Mode:** Choose whether pages taken from Document 2 are removed (shortening Doc 2) or kept intact.
- **One-Tap Deletion:** Remove or restore individual pages from either document.
- **Visual Thumbnails:** Real-time page previews powered by PDF.js.
- **Private & Local:** Everything runs client-side using `pdf-lib`. No documents ever leave your device.
- **Mobile-Friendly & PWA-Ready:** Works smoothly on phones and desktops, and can be added to your home screen.

## How to Use
1. Upload **Document 1** and **Document 2** (or click **Try with Sample PDFs** to test).
2. Click any page in **Doc 1**, then click a page in **Doc 2** to swap it in. Use the trash icon to delete extra pages.
3. Download your updated **Doc 1**, your trimmed **Doc 2** (if using Cut mode), or both at once.

## Tech Stack
- HTML / JavaScript / Tailwind CSS
- [pdf-lib](https://pdf-lib.js.org/) (PDF editing & generation)
- [PDF.js](https://mozilla.github.io/pdf.js/) (page thumbnail rendering)

## License
MIT
