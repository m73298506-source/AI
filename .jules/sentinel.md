# Sentinel's Security Journal

## 2026-08-27 - Hardcoded API Keys in Sample Code
**Vulnerability:** A hardcoded Google Gemini API key was present in `README.md` code snippets and instructions.
**Learning:** Sample code and documentation examples can inadvertently leak sensitive API keys or credentials.
**Prevention:** Always use environment variables (e.g., `os.environ.get("GEMINI_API_KEY")`) even in README/documentation code snippets.
