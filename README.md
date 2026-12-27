# pdf-rafi

A lightweight, client-side web utility to **Remove**, **Replace**, **Swap**, and **Insert** pages between **PDF 1** and **PDF 2**—all directly in your browser with real thumbnail previews and zero file uploads.

## Features
- **4 Focused Modes (Tabbed UI with Visual Diagrams):**
  - **Remove:** Delete pages from **PDF 1** (`PDF 1 [4] → ✕`).
  - **Replace:** Put a page from **PDF 2** over a page in **PDF 1** (`PDF 2 [3] → PDF 1 [4]`).
  - **Swap:** Trade a page from **PDF 1** with a page from **PDF 2** (`PDF 1 [5] ⇄ PDF 2 [7]`). Both PDFs keep their exact page count.
  - **Insert:** Add a single page or range from **PDF 2** into **PDF 1** after any page without deleting anything (`[4] | P2 [5–10] | [5]`).
- **Safe-Default Copy Mode:** **PDF 2** stays intact by default. A clear checkbox—*“Also remove these pages from PDF 2”*—appears only inside **Replace** and **Insert** when you want to move pages out.
- **Mode-Driven Visual Thumbnails:** Selecting a tab updates the thumbnail grids with step-by-step guidance so you can tap pages visually or type page numbers manually.
- **Live Preview & Reordering:** Color-coded preview strips show both **Updated PDF 1** and **Remaining / Updated PDF 2** before you save. Drag and drop pages inside **Updated PDF 1** to fine-tune the final order.
- **Conflict Validation:** Automatically catches out-of-range pages, duplicate targets, and conflicting rules before generating files.
- **Private & Local:** 100% client-side processing powered by `pdf-lib` and `PDF.js`. Your documents never leave your device.
- **Mobile-Friendly & PWA-Ready:** Installable on Android and iOS home screens with offline caching support.

## How to Use
1. Upload **PDF 1** and **PDF 2** (or tap **Try with Sample PDFs** to test instantly).
2. Pick one of the 4 tabs: **Remove**, **Replace**, **Swap**, or **Insert**.
3. Follow the guided thumbnail prompts (or enter page numbers manually) to add rules as clean, removable chips.
4. Check the live **Preview**, then tap **Create PDFs** to download **Updated PDF 1**, **Updated PDF 2**, or both.

## Tech Stack
- Single-file HTML / JavaScript / Tailwind CSS
- [pdf-lib](https://pdf-lib.js.org/) (client-side PDF manipulation & generation)
- [PDF.js](https://mozilla.github.io/pdf.js/) (real-time page thumbnail rendering)
- Web App Manifest & Service Worker (`manifest.json`, `sw.js`) for PWA support

## License
MIT