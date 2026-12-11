# VisualCI feature sheet

A two-page sheet about [VisualCI](https://visualci.com), printed to PDF from `sheet.html` by Chrome in CI.

VisualCI compares each new PDF with the approved one. Once a change is approved on `main`, VisualCI's public gallery publishes it:

- The PDF: https://app.visualci.com/g/visualcihq/visualci-feature-sheet/visualci-feature-sheet.pdf
- Its pages as images: https://app.visualci.com/g/visualcihq/visualci-feature-sheet/visualci-feature-sheet/page-1.png
- The manifest listing both: https://app.visualci.com/g/visualcihq/visualci-feature-sheet/gallery.json

The gallery group in `visualci.yml` sets `pdfs: true`, which is what publishes PDFs.
