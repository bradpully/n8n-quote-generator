# n8n to App — Quote Generator

Generate professional project quotes instantly. Fill out a form with a project description, estimated hours, and client type — click "Get Quote" — and receive a formatted price estimate, scope summary, and delivery timeline powered by an n8n workflow.

---

## The WAT Framework

| Letter | Stands For | Role | Location |
|--------|------------|------|----------|
| **W** | Workflows | Step-by-step procedure files that define what to do and in what order | `workflows/` |
| **A** | Agent | Claude Code — reads workflows, reasons about steps, executes them | *(you are here)* |
| **T** | Tools | Scripts and integrations the agent calls to get things done | `tools/` |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Frontend (Vanilla HTML5 + plain JS)                    │
│  index.html                                             │
│  ├── Quote form (projectDescription, hours, clientType) │
│  └── Results panel (price, scope, timeline)             │
└────────────────────┬────────────────────────────────────┘
                     │ HTTP POST (JSON payload)
                     ▼
┌─────────────────────────────────────────────────────────┐
│  n8n Webhook (external — no backend in this repo)       │
│  POST https://[your-n8n-instance]/webhook/[path]        │
│  ├── Processes input with AI                            │
│  └── Returns quote JSON                                 │
└─────────────────────────────────────────────────────────┘
```

**Communication flow:**
1. User fills out the form in the browser
2. Browser sends `POST` to the n8n webhook URL with a JSON payload
3. n8n workflow processes the input and returns a quote JSON object
4. Frontend parses the response and renders the formatted quote

---

## Tech Stack

- **HTML5** — semantic markup, fully self-contained single file
- **Plain JavaScript (ES modules)** — no framework, no build step, no `node_modules`
- **CSS** — inline in `index.html`; uses Pretext layout conventions (from `/design-html` skill) for real text reflow and computed heights
- **No dependencies** — zero external CDN links, zero npm packages
- **No build step** — files are served directly as static assets

This is intentionally simpler than the `ai-lead-qualifier` project (no Next.js, no Tailwind, no auth, no billing, no server-side routing).

---

## File Structure

```
n8n to app/
├── CLAUDE.md                      ← this file
├── index.html                     ← entire app: markup + styles + JS
├── .gitignore
├── workflows/
│   └── build-quote-generator.md  ← how to design, build, and deploy this app
└── temp/                         ← ephemeral scratch (gitignored)
    └── outputs/                  ← design exports, screenshots
```

The primary deliverable is a single `index.html`. If CSS grows beyond ~200 lines during the `/design-html` finalization step it may be split into `style.css`, but the default target is fully self-contained.

---

## Form Fields

| Field | HTML element | Type / Options | Required |
|-------|-------------|----------------|----------|
| `projectDescription` | `<textarea>` | Free text — describe the project scope | Yes |
| `estimatedHours` | `<input>` | `type="number"`, min 1 | Yes |
| `clientType` | `<select>` | `Startup` / `SMB` / `Enterprise` | Yes |

---

## n8n Webhook Integration

### Webhook URL

```
TODO: Replace with your actual n8n webhook URL before deploying.
```

Store the URL as a constant at the top of the JavaScript section in `index.html`:

```js
const WEBHOOK_URL = "https://your-n8n-instance.com/webhook/quote-generator";
```

### POST Payload Shape

The frontend sends a JSON body with `Content-Type: application/json`:

```json
{
  "projectDescription": "string — user-provided project scope",
  "estimatedHours": 40,
  "clientType": "Startup | SMB | Enterprise"
}
```

### Expected Response Shape

The n8n workflow must return a JSON object in this shape:

```json
{
  "priceEstimate": "string — e.g. '$12,000 – $15,000'",
  "scopeSummary": "string — 2–4 sentence summary of what is included",
  "deliveryTimeline": "string — e.g. '4–6 weeks'",
  "assumptions": ["string", "string"],
  "disclaimer": "string — optional fine print"
}
```

`assumptions` and `disclaimer` are optional. The frontend should render nothing for missing optional fields rather than crashing.

---

## Design Workflow

Follow these steps in order. Do not skip ahead.

### Step 1 — Generate design variants

```
/design-shotgun
```

- Generates 3+ visual design directions
- Show all variants to the user and get explicit approval before proceeding
- Do not move to Step 2 without a confirmed choice

### Step 2 — Finalize to production HTML

```
/design-html
```

- Run after the user approves a design direction from Step 1
- Outputs a single, self-contained `index.html` with inline CSS
- Uses Pretext conventions: text reflows, heights are computed, layout is dynamic
- Zero external dependencies — no CDN links in the output
- Form interaction and fetch logic must be wired in the same file

### Step 3 — QA the live output

```
/design-review
```

- Open the file via `python3 -m http.server 8080`
- Verify rendering on mobile (375px) and desktop (1280px)
- Verify loading state, error state, empty state, and a successful quote response

### Design Constraints

Enforce these in both Step 1 and Step 2:

- Responsive at 375px (mobile) and 1280px (desktop) minimum
- No AI slop patterns: no gradient hero blobs, no fake testimonials, no stock-photo placeholders, no generic SaaS copy
- Body text minimum 15px, WCAG AA contrast for all text
- The quote result panel must feel like a real document or invoice — not a chat bubble
- Loading state must be clearly visible (spinner or skeleton, not just a disabled button)
- Error state must show a human-readable message — not a raw JSON dump

---

## GitHub Deployment

**Repo URL:** `TODO — create a new GitHub repository and record the URL here`

### Push using GitHub MCP

This project uses the GitHub MCP integration to push static files directly. No local `git` setup is required.

**Steps:**
1. Create a new GitHub repo (public or private)
2. Update the repo URL in this file
3. Push `index.html` (and `style.css` if split) using the GitHub MCP `create_file` tool
4. Enable GitHub Pages: repo Settings → Pages → Source: `main` branch, root folder
5. App will be live at `https://[username].github.io/[repo-name]/`

**Push:** `index.html`, `style.css` (if split), `.gitignore`

**Do not push:** `temp/` contents, or any file containing the live webhook URL if the repo is public

---

## Development Commands

### Preview locally

```bash
python3 -m http.server 8080
# Open: http://localhost:8080
```

### Test the webhook manually

```bash
curl -X POST https://your-n8n-instance.com/webhook/quote-generator \
  -H "Content-Type: application/json" \
  -d '{
    "projectDescription": "Build a customer portal with login, dashboard, and invoice history",
    "estimatedHours": 80,
    "clientType": "SMB"
  }'
```

---

## What You Must Provide

Nothing works end-to-end until all four items below are resolved.

| Item | Status | Where to configure |
|------|--------|--------------------|
| **n8n webhook URL** | TODO | Top of `index.html` as `WEBHOOK_URL` constant |
| **n8n workflow** | TODO | Build and activate in your n8n instance; must return the response shape above |
| **GitHub repo URL** | TODO | Deployment section of this CLAUDE.md |
| **GitHub Pages enabled** | TODO | Repo Settings → Pages → Source: main branch |

---

## Constraints

- **No auth** — no login, no API keys in the browser, no session management
- **No backend** — no server, no Node process, no serverless function in this repo; all intelligence lives in the n8n workflow
- **No build tools** — no webpack, no Vite, no TypeScript compilation, no npm install
- **No external dependencies** — no CDN links to any library; all styles and logic are inline
- **No framework** — vanilla HTML and plain JS only
- **Responsive required** — must function and look correct at 375px and 1280px minimum
- **No AI slop design** — avoid generic patterns (gradient blobs, hollow feature grids, "Trusted by 10,000+ teams" banners)
- **Single deliverable** — the entire app is `index.html`; needing multiple JS files is a sign the design has gone off-track
