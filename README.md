# MBA Copilot

A personal AI assistant that answers from your own documents. For each question it finds the passages that match best, answers from them, and shows which ones it used (RAG, or Retrieval-Augmented Generation).

**Stack:** Next.js + Python (FastAPI) + Pinecone + OpenAI

## What it does

- **Answers with sources.** Every answer lists the passages it read and how closely each one matched the question.
- **Compares with plain AI.** A switch puts the same model without your documents beside the copilot, so you can see what retrieval adds.
- **Says when the documents fall short.** Weak matches are flagged instead of being passed off as an answer.
- **Organizes documents in folders.** Tick the files or folders you want each question to search.
- **Lets you tune it.** Change the model, the number of passages, the minimum relevance and the instructions in Settings.
- **Stays private.** The site sits behind a password, and uploads go through a private file store.

It reads PDF, Word, PowerPoint, text, Markdown and CSV files. It reads text only, so scanned pages, and charts saved as pictures, give it nothing to work from.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Local Development](#local-development)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [Troubleshooting](#troubleshooting)
- [Cost Estimates](#cost-estimates)

---

## Quick Start

A coding agent in VS Code (Claude Code or Codex) does the technical setup with you. It takes about an hour, and you can stop after any stage and pick up later.

### Step 1: Create your accounts

1. **GitHub:** [github.com/signup](https://github.com/signup)
2. **Vercel** (hosts your site): [vercel.com/signup](https://vercel.com/signup), on the free **Hobby** plan, with **Continue with GitHub**
3. **Pinecone** (stores your documents' text): [app.pinecone.io](https://app.pinecone.io). It shows your API key only once, so save it in your password manager.

### Step 2: Fork and clone the repo

Click **Fork** at the top right of this page, then clone your fork and open the folder in VS Code.

```bash
git clone https://github.com/YOUR_USERNAME/mba-copilot.git
```

### Step 3: Get your keys

- **AI key:** create one at [platform.openai.com](https://platform.openai.com/api-keys). A key for an OpenAI-compatible endpoint also works, and Columbia Business School's is built in as an option. A Claude (Anthropic) key won't work, because the copilot also needs an embedding model to search your documents.
- **Pinecone key:** the one you saved in Step 1, or a new one from **API keys** in Pinecone.

Never paste a key into your agent's chat. During setup, a page on your own computer opens for them, and it's the only place you type them.

### Step 4: Set it up with your agent

Open your agent's chat in VS Code and type:

> Set up my MBA Copilot

It works through five stages and pauses after each one so you can check the result.

1. **Tools on your computer:** installs what's missing and signs you in to Vercel.
2. **Your Vercel project:** you import your fork at [vercel.com/new](https://vercel.com/new), and the agent links it to your folder.
3. **Your keys:** the key page opens. Paste your keys, choose a site password, and click **Save and test my keys**.
4. **File storage and access:** creates a private file store and rebuilds your site.
5. **Final check:** tests everything and gives you your site's address.

If something stops working later, tell your agent *my copilot isn't working*.

### Sharing and updates

- **Sharing:** anyone with your address and password can ask questions on your AI key, see answers from all your documents, and upload or delete files. Share it only with people you trust. To stop sharing, ask your agent to *change my copilot's password*, which signs everyone out.
- **Privacy:** your documents' text goes to your AI provider and to Pinecone, so upload only what you're allowed to send there.
- **Updates:** Vercel rebuilds your site whenever your fork's `main` branch changes.

---

## Local Development

### Prerequisites

Works on **Windows and macOS**. You need two tools:

- <a href="https://nodejs.org/" target="_blank">Node.js 26</a> (the current LTS) — runs the Next.js frontend and the project scripts
- <a href="https://docs.astral.sh/uv/" target="_blank">uv</a> — installs Python 3.12 and the backend's dependencies for you

```bash
# macOS (Homebrew)
brew install node uv
```

```powershell
# Windows (PowerShell)
winget install OpenJS.NodeJS.LTS
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

<a href="https://mise.jdx.dev/" target="_blank">mise</a> is optional: it pins the same versions, auto-loads `.env`, and its tasks wrap the main npm scripts below (`mise run dev-all` for `npm run dev:all`, and so on) plus Python-only `format`, `check` and `typecheck`; `mise tasks` lists them.

### Quick Start

```bash
# One-time setup: installs Node packages, then Python 3.12 + backend deps (via uv)
npm run setup

# Enter your keys in the page that opens; it writes .env (and creates AUTH_SECRET)
npm run keys

# Start both servers (frontend on :3000, backend on :8000); Ctrl+C stops both
npm run dev:all
```

Or run them separately, in two terminals: `npm run dev:api` (backend) and `npm run dev` (frontend). You can also copy `.env.example` to `.env` and fill it in by hand.

> **Large uploads locally:** files over 4 MB go through Vercel Blob, so they need Blob credentials on your machine — run `npx vercel link`, then `npx vercel env pull` in your own terminal (this repo blocks agents from pulling keys; it writes short-lived credentials to `.env.local`; the store's connection must include the **Development** environment — Storage → your store → Projects), or add a `BLOB_READ_WRITE_TOKEN` to `.env`. Smaller files work without it.

### Tasks

The same commands work in PowerShell and in macOS/Linux shells:

```bash
npm run setup         # Install Node (npm) + Python (uv) dependencies
npm run keys          # Key page: enter your keys; writes .env, creates the index, updates Vercel
npm run doctor        # Check every part of the setup and say how to fix what's wrong
npm run dev:all       # Start frontend (:3000) and backend (:8000) together
npm run dev           # Frontend only (Next.js)
npm run dev:api       # Backend only (FastAPI)
npm run build         # Build the Next.js app for production
npm test              # Python tests (pytest) + script tests (node --test)
npm run lint          # Lint TypeScript (eslint)
npm run smoke         # Start both servers, check they answer, then stop them
npm run check:live    # Live check with your .env: one chat call + a throwaway vector in Pinecone
npm run requirements  # Export requirements.txt from uv.lock for Vercel (after dep changes)
npm run env:push      # Push .env values to your linked Vercel project (prints names only)
npm run clean         # Remove build artifacts and caches
npm run nuke          # Full reset (removes .venv + node_modules), then run npm run setup
```

Python formatting and type checks run through uv: `uv run ruff format .`, `uv run ruff check .`, `uv run ty check` (or `mise run format` / `mise run check`).

### How Local Development Works

```
┌─────────────────────────────────────────┐
│         http://localhost:3000           │
│              (Next.js)                  │
│                                         │
│  Your browser talks to Next.js, which   │
│  gates /api/backend/* with the session  │
│  and forwards to the Python backend     │
└─────────────────────────────────────────┘
                    │
                    │ /api/backend/* (authenticated)
                    ▼
┌─────────────────────────────────────────┐
│         http://localhost:8000           │
│            (FastAPI/Python)             │
│                                         │
│  Handles all backend logic:             │
│  • Document processing                  │
│  • Embeddings                           │
│  • Pinecone operations                  │
│  • Chat completions                     │
└─────────────────────────────────────────┘
```

In development the Next.js `/api/backend/*` route verifies the session and forwards requests to FastAPI on `localhost:8000`. In production, `vercel.json` routes `/backend/*` to the Python serverless function, and that same `/api/backend/*` route forwards to it with an internal-auth header.

### Environment Variables

`npm run keys` fills these in for you. By hand, copy `.env.example` to `.env`.

| Variable           | Required | Description                                                                                  |
| ------------------ | -------- | -------------------------------------------------------------------------------------------- |
| `AUTH_SECRET`      | Yes      | Server-side key that signs login sessions. `npm run keys` generates it; by hand: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` |
| `AUTH_PASSWORD`    | Yes      | Password for accessing the app                                                               |
| `OPENAI_API_KEY`   | Yes      | Your OpenAI API key (or a key for a compatible endpoint)                                              |
| `OPENAI_BASE_URL`  | Yes      | OpenAI endpoint: `https://api.openai.com/v1` or `https://cbsai.business.columbia.edu/api/v1` |
| `PINECONE_API_KEY` | Yes      | Your Pinecone API key                                                                        |
| `PINECONE_INDEX`   | No       | Index name (default: `mba-copilot`; `npm run keys` creates it)                               |

---

## Project Structure

```
mba-copilot/
├── serverless/
│   └── backend/
│       └── index.py          # Python backend (FastAPI): chunking, embeddings, Pinecone, RAG
├── app/
│   ├── layout.tsx            # Next.js layout
│   ├── page.tsx              # Main chat UI
│   ├── components/           # DocumentTree, SettingsModal, PasswordGate, ...
│   ├── api/backend/[...path]/ # Authenticated proxy to the Python backend
│   ├── api/upload-chunk/     # Chunked large-file upload
│   └── types.ts              # TypeScript types
├── lib/                      # Shared helpers: backend proxy headers, Blob signed links (+ tests)
├── scripts/                  # Cross-platform scripts: keys, doctor, env:push, clean, smoke test (+ tests)
├── auth.ts, proxy.ts         # NextAuth (proxy.ts is Next 16's renamed middleware)
├── tests/                    # Python tests (pytest)
├── AGENTS.md                 # Instructions for coding agents (Claude Code reads it through CLAUDE.md)
├── .agents/skills/           # The setup-copilot skill your agent follows
├── .claude/                  # Claude Code settings + a pointer to the setup skill
├── .mise.toml                # Optional: tool versions + .env loading; tasks wrap the npm scripts
├── pyproject.toml            # Python dependencies (uv)
├── requirements.txt          # Exported from uv.lock for Vercel's Python build (npm run requirements)
├── package.json              # Node dependencies + the cross-platform npm scripts
├── vercel.json               # Vercel config (routes /backend/* to Python)
├── .env.example              # Environment template
└── README.md
```

---

## Customization

You can make any of these changes yourself, or ask your agent to (for example: *make the answers shorter*).

### Change the Model, Passages and Minimum Relevance

Anyone using the copilot can change these in its **Settings** panel; their choices are saved in that browser only. Everyone starts from `DEFAULT_SETTINGS` in `app/types.ts`:

```typescript
chat_model: 'gpt-4o-mini',  // Model for answers; AVAILABLE_MODELS lists the choices
top_k: 8,                   // Passages the AI reads per question ("Passages to Use")
min_score: 0.3,             // Relevance a passage needs ("Minimum Relevance")
```

Keep the defaults of `ChatSettings` in `serverless/backend/index.py` the same: a test checks that they match. Before adding a model to `AVAILABLE_MODELS`, check that your AI endpoint serves it.

### Customize the System Prompt

Change `system_prompt` in `DEFAULT_SETTINGS` (`app/types.ts`) and `DEFAULT_SYSTEM_PROMPT` in `serverless/backend/index.py` to the same text (a test checks). A browser where someone saved their own prompt in Settings keeps it; everyone else gets the new default.

### Adjust RAG Settings

In the `Config` class in `serverless/backend/index.py` (chunking is token-based):

```python
CHUNK_TOKENS_DOCS = 800          # Tokens per chunk
CHUNK_OVERLAP_TOKENS_DOCS = 150  # Token overlap between chunks
RETRIEVAL_TOP_K = 20             # Candidate passages retrieved from Pinecone per question
```

New chunk sizes apply to documents uploaded afterwards; upload older documents again to re-chunk them.

### Change Colors

Edit `tailwind.config.ts` to change the Columbia Blue palette:

```typescript
colors: {
  columbia: {
    500: '#0c87f2',  // Primary
    600: '#006fcf',  // Darker
    // ...
  },
},
```

---

## Troubleshooting

**First step for any problem:** ask your agent to run `npm run doctor`. It checks your keys, your Pinecone index, the values on Vercel, the file store and your site, and says how to fix each problem it finds.

### Local Development Issues

**"node" or "uv" not found, or the wrong Node version**

- Install Node 26 (LTS) and uv — see [Prerequisites](#prerequisites) — then open a new terminal so your `PATH` picks them up.
- Using mise instead? `mise install` installs the pinned versions.

**Windows: "running scripts is disabled on this system"**

- PowerShell is blocking npm's launcher. Use `npm.cmd` / `npx.cmd` instead of `npm` / `npx`, or allow local scripts once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

**"Cannot connect to backend"**

- Make sure you ran `npm run dev:all` or `npm run dev:api`
- Check that port 8000 is free: `lsof -i :8000` (macOS) or `netstat -ano | findstr :8000` (Windows)
- Verify `.env` exists with valid API keys (`npm run doctor` checks them)

**"Module not found" in Python**

```bash
npm run nuke
npm run setup
```

**"CORS error"**

- Access via `localhost:3000`, not `127.0.0.1:3000`

### Deployment Issues

**A "Setup needs attention" banner appears after you sign in**

- The app's own checks found a misconfigured key, index, or store, and the banner names what to fix. Ask your agent to fix it (for a key, it opens the key page; for the file store, it creates or replaces it) and to rebuild your site. Vercel only uses new values after a rebuild.

**Pinecone errors**

- **Dimension mismatch** — the index must be exactly **1024** dimensions to match `text-embedding-3-large`. Delete the index in the Pinecone console, then ask your agent to run `npm run keys` again: it creates a correct one.
- **Index not found** — `PINECONE_INDEX` must match the index name exactly (case-sensitive); `npm run keys` creates `mba-copilot` if it's missing.
- **Invalid API key** — create a new key in the Pinecone console, then ask your agent to *change my Pinecone key*: it opens the key page.

**Upload fails**

- Small files (< 4 MB) post to `/api/backend/extract` directly. Large files use chunked uploads through Vercel Blob — confirm the Blob store is connected and **Private** (setup stage 4); the setup banner will flag it if not.
- Supported formats: PDF, DOCX, PPTX, TXT, MD, CSV.
- A flaky part can transiently fail; the browser retries each part up to 3 times. If a file still fails, try a smaller one — very large files (~80 MB+) may exceed Vercel's per-function limits even with chunked uploads.

**API errors**

- Ask your agent to run `npm run doctor`. To replace a key, ask your agent to change it: it opens the key page, then rebuilds your site.
- Check Vercel → Functions logs for the underlying error.

### Authentication Issues

**The sign-in page says your password is wrong**

1. Check you're typing the password you chose in the key page (it's case-sensitive).
2. Changed it recently? The site uses the new one only after a rebuild.
3. Forgot it? Ask your agent to *change my copilot's password*.

**Can't sign in at all, or another error appears**

- Ask your agent to run `npm run doctor`: it checks that `AUTH_SECRET` and `AUTH_PASSWORD` are set on Vercel.
- Clear your browser's cookies for the site and try again.

**Session expires too quickly:**

- Sessions last 30 days by default
- If `AUTH_SECRET` changes, all sessions are invalidated
- Clearing browser cookies will also log you out

### Getting Help

1. Ask your agent to run `npm run doctor`, which names anything that is missing (its output contains no keys or passwords)
2. Check the Vercel function logs for error details
3. Open an issue on this repository

---

## Cost Estimates

| Service         | Free Tier                   | Typical Usage    |
| --------------- | --------------------------- | ---------------- |
| **Pinecone**    | 2GB storage, 1M reads/month | $0               |
| **OpenAI**      | Pay-as-you-go               | A few dollars    |
| **Vercel**      | Hobby plan free             | $0               |
| **Vercel Blob** | 500MB storage               | $0\*             |

**\*Vercel Blob:** Upload parts go to a **private** Blob store and are deleted right after the file is processed. Only the text embeddings persist (in Pinecone).

---

## Credits and License

Built on the open [MBA Copilot template](https://github.com/malekbensliman/mba-copilot) by Malek Ben Sliman.

MIT. Use and modify freely.
