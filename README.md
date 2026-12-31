# Fine-Print

Fine Print is a plain-language reader for rental agreements, bills, notices, terms of service, and privacy policies. It uses AI to score documents, highlights risky clauses, explains what they mean in plain language, and protects uploader privacy with client-side redaction.

## Project Structure

```text
Fine-Print/
├── index.html      # Page markup and external stylesheet/script links
├── css/
│   └── styles.css  # Layout, typography, animations, zoom interactions, and responsive styles
├── js/
│   └── app.js      # UI interactions, Privacy Guard redaction, AI scoring, fallback checks, and ratings
└── README.md       # Project overview and repository structure
```

## Features

- **Workspace-first layout:** Upload/paste workspace and reading window open at the start of the page.
- **Drag & drop + prominent upload button:** Supports `.txt` and `.md` files (up to 2 MB, trimmed to 14,000 characters).
- **AI document scoring:** Uploaded files, samples, and manual reviews use **Gemini 3.8 Flash (High reasoning)** via Firebase AI (`GoogleAIBackend`) with structured JSON schema output, exact weighted 4-category rubrics for both agreements (`doc`) and Terms & Conditions (`terms`), in-memory caching, and automatic failover to `gemini-3.6-flash`, `gemini-3.5-flash-lite`, and local weighted phrase checks if unavailable.
- **Privacy Guard (on by default):** Automatically masks emails, UPI IDs, PAN, IFSC, Aadhaar/12-digit IDs, card/account numbers, and phone numbers locally in the browser *before* sending text to AI. Filenames and document text are never logged or stored.
- **Interactive "How it works" zoom:** Hover, focus, or click steps to smoothly zoom them in while sibling steps zoom out.

## Running Locally

Because `js/app.js` is loaded as an ES module (`type="module"`), serve the directory over a local HTTP server instead of opening `index.html` directly via `file://`:

```bash
# Example with Python
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Notes

- Live AI reviews send the (locally redacted when Privacy Guard is on) document text to Google Gemini through Firebase (`firebase-ai`).
- Anonymous star ratings are stored in Firebase Firestore (with a `localStorage` fallback) and never include your document text or filename.
- Fine Print is for informational purposes only and is not legal advice.
