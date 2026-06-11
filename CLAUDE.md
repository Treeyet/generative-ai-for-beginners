# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A Microsoft-sponsored open-source curriculum: **18 lessons** teaching Generative AI from fundamentals to advanced topics (RAG, agents, fine-tuning). Each lesson is either a "Learn" lesson (theory + reading) or a "Build" lesson (working code examples). Code examples are provided in Python, TypeScript, and sometimes C#/.NET.

## Environment Setup

Copy `.env.copy` to `.env` at the repo root (or inside a lesson's language folder) and fill in credentials:

```
AZURE_OPENAI_ENDPOINT=...
AZURE_OPENAI_DEPLOYMENT=...
AZURE_OPENAI_KEY=...
AZURE_OPENAI_EMBEDDINGS_DEPLOYMENT=...
OPENAI_API_KEY=...
```

All code supports **both** Azure OpenAI and OpenAI API. Python files prefixed `aoai-` use Azure OpenAI; `oai-` use the OpenAI API directly.

**Python setup:**
```bash
pip install -r requirements.txt
pip install python-dotenv openai   # also done by devcontainer post-create
```

**TypeScript setup (per lesson):**
```bash
cd <lesson>/typescript/<app-folder>
npm install
npm run build   # tsc compile
npm start       # nodemon watch mode
```

**Dev container** (`mcr.microsoft.com/devcontainers/universal:2`) auto-installs Python dependencies on creation.

## Repository Structure

Lessons are numbered directories (`00-course-setup/` through `18-fine-tuning/`). "Build" lessons (06, 07, 08, 09, 11, 15, 16, 17) contain:

```
<lesson>/
  README.md            # Lesson content
  python/
    oai-*.py           # OpenAI API examples
    aoai-*.py          # Azure OpenAI examples
    *-assignment.ipynb # Student notebook
    requirements.txt   # Lesson-specific deps (if needed)
  typescript/
    <app-name>/
      src/main.ts
      package.json
      tsconfig.json
      .env-sample
  dotnet/              # C# examples (select lessons)
  images/
  translations/        # cn, ja-jp, ko, pt-br, es-mx
```

"Learn" lessons only contain `README.md`, `images/`, and `translations/`.

## CI/CD — What Gets Validated on PRs

Four GitHub Actions checks run on every PR touching `.md` or `.ipynb` files:

1. **Broken relative paths** — all `./` and `../` links must resolve
2. **Paths have tracking** — every relative link must include `?wt.mc_id=` or `&wt.mc_id=`
3. **URLs have tracking** — all URLs from `github.com`, `microsoft.com`, `visualstudio.com`, `aka.ms`, `azure.com` must include a tracking ID
4. **No locale in URLs** — URLs must not contain `/en-us/` or `/en/`

When editing Markdown, always append `?WT.mc_id=academic-105485-koreyst` to new relative links and to external Microsoft/GitHub URLs. Existing tracking IDs in the file show the correct format to follow.

## Markdown / Content Conventions

- All images go in `./images/` with descriptive English names (dashes, no spaces)
- Relative links use `./` (current dir) or `../` (parent dir) prefix
- No country-specific locale in any URL
- Translations are complete (no partial translations accepted); one PR per full translation set
- Do not use machine translation — human-quality only

## Lesson Notebooks

Jupyter notebooks (`*-assignment.ipynb`) are the student deliverable for Build lessons. Solution scripts (`.py`) accompany them. When modifying notebooks, keep the assignment structure intact.

## Documentation Site

The repo is served as a Docsify site (entry: `index.html`). Navigation is in `docs/_navbar.md` and `docs/_sidebar.md`. To convert to PDF: `npm run convert` (uses `docsify-to-pdf`).
