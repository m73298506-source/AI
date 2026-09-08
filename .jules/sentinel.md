# Sentinel Security Journal

## 2026-09-08 - Hardcoded API Key Exposure in Documentation
**Vulnerability:** A hardcoded Google Gemini API key string was committed directly into the README.md documentation and example snippets.
**Learning:** Sample code in READMEs and documentation is frequently copied or checked in with live credentials instead of placeholders or environment variable retrievals.
**Prevention:** Always load sensitive API keys from environment variables (e.g. `os.environ.get("GEMINI_API_KEY")`) even in code snippets in documentation.
