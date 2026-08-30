# Sentinel's Security Journal

## 2026-08-30 - Hardcoded API Key in README Documentation
**Vulnerability:** A hardcoded Google Gemini API key was committed in code snippets and explanations in `README.md`.
**Learning:** Hardcoding credentials in documentation or sample code poses a major credential leak risk if pushed to public/shared repositories.
**Prevention:** Always use environment variables (e.g., `os.environ.get("GEMINI_API_KEY", "YOUR_API_KEY")`) even in README/documentation code snippets.
