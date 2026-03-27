---
name: nano-pdf
description: "Edit PDFs with natural-language instructions using the nano-pdf CLI."
---

# nano-pdf

Use to apply edits to a specific page in a PDF using a natural-language instruction.

## Quick start

```bash
nano-pdf edit --input document.pdf --output edited.pdf --page 0 --instruction "Replace the header text with 'New Title'"
```

## Notes

- Page numbers are 0-based or 1-based depending on the tool's version/config
- Always sanity-check the output PDF before sending it out
- The nano-pdf CLI must be installed: `npm install -g nano-pdf` or `brew install nano-pdf`
