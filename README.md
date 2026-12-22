# DSA Drill

A zero-backend, single-file PWA for **DSA pattern recognition** and **C++ OA prep**. Built to run on PC and Android with FSRS spaced repetition, weakness-targeted problem selection, automatic Groq grading, and conditional streak notifications—all hosted free on GitHub Pages.

**Live Demo:** [https://rudrakshparsai.github.io/dsa-drill](https://rudrakshparsai.github.io/dsa-drill/)

---

## Why This Exists

LLMs are good at critiquing *why* a wrong pattern breaks on a constraint, and bad at tracking long-term memory or scheduling reviews. DSA Drill splits the job cleanly:

* **Deterministic JS owns memory & scheduling** (`ts-fsrs` + per-topic accuracy tracking).
* **Groq owns language** (expanding concise cards into full OA-style statements with examples/constraints, and grading your free-text pattern + complexity guess).
* **One private GitHub Gist owns sync** across PC and Android—no database, no auth server, no build step.

---

## Features

* **FSRS Spaced Repetition:** Overdue cards are always served first using `ts-fsrs` (`Again / Hard / Good / Easy`, keyboard shortcuts `1–4`).
* **Weakness-Targeted New Cards:** Unseen problems are picked from your lowest smoothed accuracy topic `(hits + 1) / (attempts + 2)` with a 15% random wildcard so strong topics stay cold-tested.
* **100-Problem Placement Bank (`problems.json`):** Evenly split across 10 core topics (10 problems each) with decoy-trap breakdowns and C++ OA gotchas.
* **Auto-Expanding Prompts + Groq Critique:** Expands cards into full OA statements (cached in `localStorage`) and grades your guess automatically on reveal. Supports switching models (`openai/gpt-oss-20b`, `openai/gpt-oss-120b`, `qwen/qwen3.8-27b`) in Setup.
* **Streak Punch-Card Calendar & Weakness Radar:** Tracks daily review volume (IST) and surfaces your lowest-accuracy patterns below the card.
* **Conditional Streak Nudges:** A 3-shot GitHub Actions cron (7 PM, 9 PM, 11 PM IST) reads your Gist and pings `ntfy` only if you haven't reviewed yet that day.

---

## Architecture

```text
dsa-drill/
├── index.html                         # Single-file PWA (UI, FSRS, Gist sync, Groq, Calendar)
├── problems.json                      # 100 placement DSA cards (10 topics × 10 problems)
└── .github/workflows/streak-nudge.yml # Daily 3-shot cron -> checks Gist -> pings ntfy
```

| Layer | Implementation |
| :--- | :--- |
| Frontend & PWA | Vanilla HTML/CSS/JS, installable via "Add to Home Screen" |
| Spaced Repetition | `ts-fsrs` (loaded via `esm.sh`, zero build step) |
| Cross-Device Sync | Private GitHub Gist (`state.json`) |
| AI Grading & Expansion | Groq API (client-side, user-supplied key) |
| Notifications | GitHub Actions cron + `ntfy.sh` |

---

## Self-Hosting Setup

### 1. Fork & Enable GitHub Pages
1. Fork this repository (keep it **Public** for free GitHub Pages and Actions).
2. Go to **Settings → Pages → Branch: `main` / `(root)` → Save**.

### 2. Create the Sync Gist & Token
1. Go to [gist.github.com](https://gist.github.com), create a **Secret Gist** named `state.json` with:
   ```json
   {"lastReviewedDate": "", "streak": 0, "cards": {}, "patternStats": {}, "reviewLog": {}}
   ```
2. Copy the `<GIST_ID>` from the URL.
3. Create a classic GitHub Personal Access Token (**Settings → Developer settings → Tokens (classic)**) with **only the `gist` scope**.

### 3. Configure the App (PC & Android)
1. Get a free API key from [console.groq.com/keys](https://console.groq.com/keys).
2. Open your GitHub Pages URL → tap **Setup** → enter `GIST_ID`, `GIST_TOKEN`, and `groqKey` → **Save & sync**.
3. On Android Chrome, tap **⋮ → Add to Home screen** to install as a standalone app.

### 4. Enable Streak Notifications (Optional)
1. Install the **ntfy** app on Android and subscribe to a random, unguessable topic name.
2. In your repo, go to **Settings → Secrets and variables → Actions** and add:
   * `GIST_ID` — your secret Gist ID
   * `GIST_TOKEN` — your `gist`-scoped GitHub token
   * `NTFY_TOPIC` — your random `ntfy` topic
   * `PWA_URL` — `https://<your-username>.github.io/dsa-drill/`
3. Test via **Actions → DSA Streak Nudge → Run workflow**.

---

## Security & Privacy

* All API keys and tokens are stored strictly in your browser's `localStorage` and GitHub Actions Secrets—never hardcoded in the repository.
* Scope your GitHub token strictly to `gist` and keep your `ntfy` topic random.

---

## License

MIT
