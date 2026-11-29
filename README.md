# Pre-commit Redactor

An AI-powered security scanner that stops secrets and personal data from reaching your Git history. It checks your **staged files** before every commit, blocks hardcoded credentials, and automatically redacts personal information, so a mistake never becomes a "train wreck" in your repo.

It ships in two parts:

- **Backend (Python):** a scanning engine that combines fast regex rules with the Gemma model via the Google Gemini API, exposed as both a Git pre-commit hook and a FastAPI server.
- **Desktop app (Flutter):** a small floating assistant that sits on your screen. Press and hold the mic button and it scans your repo and shows the results.

---

##  Features

- **Pre-commit protection:** scans the *staged* version of each file, exactly what would be committed.
- **Two-layer detection:**
  1. *Local regex pass* (instant, no API call): hardcoded passwords, API keys, tokens, private keys, emails, and Indian mobile numbers.
  2. *AI pass (Gemma):* catches what the regexes miss, such as home addresses and other PII.
- **Three outcomes per file:**
  | Action | Meaning | What happens |
  |---|---|---|
  | `block` | Hardcoded secret found | Commit is rejected |
  | `redact` | Personal data found | File is rewritten with `[REDACTED]` and re-staged |
  | `safe` | Nothing sensitive | Commit proceeds |
- **Line-numbered findings** with type, severity, a masked snippet (the report never leaks the secret itself), and a suggested fix.
- **Fails closed:** if the scanner errors out, the commit is stopped rather than letting unscanned code through (bypass once with `git commit --no-verify`).
- **Floating voice-activated desktop UI** built with Flutter.

---

##  Architecture

```
┌──────────────────────┐    POST /scan-repo     ┌──────────────────────────┐
│  Flutter desktop app │ ─────────────────────▶ │  FastAPI backend         │
│  (floating bot,      │ ◀───────────────────── │  main.py                 │
│   push-to-talk mic)  │      JSON report       └────────────┬─────────────┘
└──────────────────────┘                                     │
                                                             ▼
┌──────────────────────┐   calls            ┌──────────────────────────────┐
│ Git pre-commit hook  │ ─────────────────▶ │  ai_director.py              │
│ pre_commit_scan.py   │                    │  regex rules + Gemma (Gemini │
└──────────────────────┘                    │  API) → block / redact / safe│
                                            └──────────────────────────────┘
```

##  Project structure

```
Train-Wreck/
├── ai_security_backend/
│   ├── ai_director.py        # Core scanner: regex detection + Gemma analysis
│   ├── main.py               # FastAPI server (POST /scan-repo)
│   ├── pre_commit_scan.py    # Git pre-commit hook logic
│   ├── install_hook.py       # Installs the hook into any git repo
│   ├── ai_model.py           # Simple wrapper returning a text verdict
│   ├── test_integration.py   # End-to-end tests (offline or --live)
│   ├── dummy_code.py         # Sample file full of fake secrets for testing
│   └── .env                  # GEMINI_API_KEY (never commit this!)
├── app/                      # Flutter desktop app
│   ├── lib/main.dart         # Floating voice-bot UI
│   └── assets/bot_icon.png
├── test_folder/              # Sample repo target used by the app
├── integration_test.py       # Quick manual scanner check
└── test_connection.py        # Checks your Gemini API connection
```

---

## 🚀Getting started

### Prerequisites

- Python 3.10+
- [Git](https://git-scm.com/)
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.13.3`) with desktop support enabled, for the app only
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### 1. Backend setup

```bash
cd ai_security_backend
pip install fastapi uvicorn python-dotenv google-genai pydantic
```

Create a `.env` file in `ai_security_backend/`:

```env
GEMINI_API_KEY=your_key_here
```

Quick sanity check that the scanner works on the bundled sample file:

```bash
python ai_director.py
```

### 2. Install the Git pre-commit hook

Point the installer at any repository you want to protect:

```bash
python install_hook.py /path/to/your/repo
```

From then on, every `git commit` in that repo is scanned automatically.

```text
[Git Plumber] COMMIT BLOCKED. Secrets found:
   - config.py: Hardcoded secret(s) found on line(s): 12
       line 12 [api_key]: api_key = "****"

Remove the secrets (use environment variables) and commit again.
```

### 3. Run the API server (for the desktop app)

```bash
cd ai_security_backend
uvicorn main:app --reload --port 8000
```

**Endpoint:** `POST /scan-repo`

```json
// Request
{ "repo_folder_path": "/path/to/your/repo" }

// Response
{
  "status": "scan_complete",
  "overall_action": "block",
  "total_files_scanned": 3,
  "total_findings": 2,
  "report": [
    {
      "file": "config.py",
      "action": "block",
      "reason": "Hardcoded secret(s) found on line(s): 12",
      "findings": [
        { "line": 12, "type": "api_key", "severity": "high",
          "message": "Hardcoded api key found.",
          "snippet": "api_key = \"****\"", "fix": "..." }
      ],
      "ai_analysis": "VULNERABILITY FOUND on line(s) 12. ..."
    }
  ]
}
```

> Run `git add` first. The server only scans files that are staged.

### 4. Run the Flutter desktop app

```bash
cd app
flutter pub get
flutter run -d windows   # or macos / linux
```

Click the floating bot icon to expand it, then **press and hold the mic button**. When you release, it scans the repo and displays a per-file verdict.

> ⚠️ The repo path is currently hardcoded in `app/lib/main.dart` (`_scanLocalRepo`). Change `repo_folder_path` to the folder you want to scan.

---

## Testing

```bash
cd ai_security_backend
python test_integration.py          # offline, uses a stand-in for the Gemini API
python test_integration.py --live   # uses your real API key from .env
```

---

## Tech stack

| Layer | Tools |
|---|---|
| AI model | Gemma (`gemma-4-26b-a4b-it`) via Google Gemini API (`google-genai`) |
| Backend | Python, FastAPI, Pydantic, python-dotenv |
| Git integration | Pre-commit hook, `git diff --cached` |
| Frontend | Flutter, `window_manager`, `avatar_glow`, `speech_to_text`, `http` |

---

##  Security notes

- Keep `.env` out of version control. Add it to `.gitignore`.
- `main.py` currently allows all CORS origins (`*`). Restrict this to your app's origin before deploying anywhere beyond local development.
- The AI pass sends file contents (after local email/phone redaction) to the Gemini API. Don't scan repos whose contents must never leave your machine.
- AI-based detection can miss things. Treat this as a safety net, not a replacement for good secret hygiene.

## Roadmap ideas

- Let users pick the repo folder from the app instead of a hardcoded path
- Act on the spoken command, not just trigger a scan
- Support more PII formats (international phone numbers, national IDs)
- Add a `.gitplumberignore` file

## 📄 License

Add a license of your choice (e.g. MIT) here.
