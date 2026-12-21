# LastLap

LastLap is an early-stage exam research tool for Indian university and autonomous-college students. It helps students discover public previous-paper sources, import papers and course material, and inspect recurring questions.

## Current features

- Build targeted Google and Bing searches from university, college, branch, semester, subject, regulation and year.
- Open PDF-focused and official-domain-focused search queries.
- Extract text from searchable PDF question papers in the browser.
- Paste question-paper text when PDF extraction is unavailable.
- Group similar question wording and show the number of distinct imported papers containing each group.
- Store unit-wise PDFs or pasted syllabus and notes, then show possible keyword-overlap matches.
- Filter question groups and export CSV analysis.
- Store papers and unit material in the current browser's local storage.

## Important limitations

- Online discovery currently creates search links. It does not crawl the web, automatically download papers, or guarantee nationwide coverage.
- Search results must be checked against their original publisher. A result is not automatically verified just because it appears in a search engine.
- Similarity grouping and unit matching are lightweight text heuristics, not an AI model. They can miss matches or group unrelated questions.
- Scanned image-only PDFs need OCR; OCR is not included.
- Question extraction works best when questions are clearly numbered.
- Data stays in the current browser and is not synced across devices.
- The app does not predict guaranteed exam questions.

## Run

Open `index.html` in a modern browser. PDF reading loads PDF.js from a CDN, so an internet connection is needed for PDF uploads. Pasted text analysis works without the PDF library.

## Roadmap

- A server-side search and ingestion service for broader source discovery.
- PDF and scanned-document OCR with quality checks.
- Stronger question similarity and syllabus mapping.
- Source verification, duplicate detection and coverage reporting.
- User accounts, cloud sync and privacy controls before any paid product launch.
