# LastLap

LastLap is an engineering previous-question-paper analyzer. Add searchable PDF papers or paste extracted paper text to identify recurring and similar questions across exam years.

## Current features

- Extract text from searchable PDF question papers in the browser.
- Paste question-paper text when PDF extraction is unavailable.
- Group similar question wording and show how many uploaded papers contain each group.
- Filter recurring questions and export an analysis CSV.
- Keep the paper library in browser local storage.

## Important limitations

- Similarity grouping is a text-based heuristic, not an AI model and not a prediction of future exam questions.
- Scanned image-only PDFs need OCR; OCR is not included.
- Question extraction works best when questions are clearly numbered.
- Data stays in the current browser and is not synced across devices.

## Run

Open `index.html` in a modern browser. PDF reading loads PDF.js from a CDN, so an internet connection is needed for PDF uploads. Pasted text analysis works without the PDF library.
