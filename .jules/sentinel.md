# Sentinel Security Journal

## 2026-08-11 - [Hardcoded Secrets in Documentation/Examples]
**Vulnerability:** A hardcoded Google Gemini API key was present in the README example code.
**Learning:** Sample code in READMEs and documentation often contains placeholder or live API keys that get checked into source control.
**Prevention:** Always load sensitive API credentials from environment variables (`os.environ.get("GEMINI_API_KEY")`) even in sample code/documentation.
