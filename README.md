# Fine-Print

Fine Print is a plain-language reader for rental agreements, bills, notices, terms of service, and privacy policies. It highlights risky clauses, explains what they mean in plain language, and suggests what to ask before you agree.

## Project Structure

```text
Fine-Print/
├── index.html      # Page markup and external stylesheet/script links
├── css/
│   └── styles.css  # Layout, typography, animations, and responsive styles
├── js/
│   └── app.js      # UI interactions, local clause checks, Firebase AI review, and ratings
└── README.md       # Project overview and repository structure
```

## Running Locally

Because `js/app.js` is loaded as an ES module (`type="module"`), serve the directory over a local HTTP server instead of opening `index.html` directly via `file://`:

```bash
# Example with Python
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Notes

- Sample reviews and live typing previews run locally in the browser.
- Live AI reviews use Google Gemini via Firebase (`firebase-ai`).
- Ratings are stored in Firebase Firestore (with a `localStorage` fallback) and never include document text.
- Fine Print is for informational purposes only and is not legal advice.
