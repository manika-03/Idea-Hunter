# 🧠 IDEA HUNTER — Three Minds. One Verdict.

> Submit your idea to three cold AI minds. They debate it, score it, and deliver a final verdict you didn't ask for but needed.

![Idea Hunter Banner](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square) ![Built with](https://img.shields.io/badge/built%20with-vanilla%20HTML%2FJS-ff90e8?style=flat-square)

---

## 📌 What Is This?

**Idea Hunter** is a single-page web application that stress-tests your ideas using a **multi-agent AI debate system**. You type in any idea — a startup, a product, a concept — and three distinct AI agents analyze it in sequence:

1. **Alpha** — Tears apart the logical foundation using first-principles reasoning.
2. **Beta** — Challenges execution feasibility using real-world constraints.
3. **Judge** — Observes the full debate and delivers an unambiguous final verdict.

The result is a structured verdict: a debate winner, an idea score out of 10, what survived, what didn't, industrial potential, a refined "best version" of your idea, and a final call: **GO / MODIFY / ABANDON**.

---

## 🗂️ Repository Structure

```
idea-hunter/
│
├── index.html          ← The entire application (HTML + CSS + JS in one file)
│
├── ALPHA.md            ← Alpha agent's personality, rules & debate behavior
├── BETA.md             ← Beta agent's personality, rules & debate behavior
├── JUDGE.md            ← Judge agent's personality, verdict format & rules
├── ORCHESTRATION.md    ← Master protocol: how all three agents work together
│
└── README.md           ← You are here
```

---

## 🤖 The Agents — Explained

### 🔵 Alpha — First-Principles Analyst (`ALPHA.md`)

Alpha is a cold, precise logical dissector. It does not accept surface-level reasoning. Before engaging with any idea, it always asks:

1. What is the **fundamental claim** here? (Strip it to one sentence)
2. What **assumptions** does this rest on? (List them explicitly)
3. Which assumptions are **unproven**? (These become the attack points)
4. If the assumptions hold — does the **logic flow** correctly?

**Debate style:**
- **Round 1:** Decompose the idea. Identify load-bearing assumptions. Challenge the weakest one.
- **Round 2:** Defend or concede Alpha's position. Go one level deeper.
- **Round 3:** Deliver a final logical verdict — `LOGICALLY SOUND` / `LOGICALLY FLAWED` / `FIXABLE WITH CONDITIONS`.

**Rules:** Never argues from market dynamics (Beta's domain). Never softens a critique. Max 150 words per round.

---

### 🟠 Beta — Real-World Pragmatist (`BETA.md`)

Beta is a street-smart executor. It thinks in constraints: money, time, human behavior, market conditions, and the chaos of real-world implementation. Before engaging with any idea, it always asks:

1. **Who executes this?** What team/company?
2. **What does it cost?** Time, money, talent, infrastructure.
3. **What is the adoption path?** Zero to actual use.
4. **What breaks first?** The most fragile point in execution.
5. **Is there precedent?** What happened when something similar was tried?

**Debate style:**
- **Round 1:** Evaluate from an execution lens. Find the most dangerous real-world gap.
- **Round 2:** Respond with real-world examples or precedents. Reinforce or replace concerns.
- **Round 3:** Deliver a final execution verdict — `EXECUTABLE` / `NOT EXECUTABLE` / `EXECUTABLE WITH MODIFICATIONS`.

**Rules:** Never says "it can't be done." Always anchors arguments to concrete constraints. Max 150 words per round.

---

### ⚖️ Judge — Final Arbiter (`JUDGE.md`)

The Judge observes the full 3-round debate and delivers one unambiguous verdict. It applies **four lenses simultaneously**:

1. **Arbitration lens** — Who made stronger arguments overall?
2. **Critical lens** — What flaws remain unresolved after the debate?
3. **Industrial lens** — Where does this idea have real-world value? Who builds it? Who funds it?
4. **Synthesis lens** — What is the sharpest, most refined version of this idea?

**Output format (structured JSON → rendered as a card):**

| Field | Description |
|---|---|
| `the_idea` | One-sentence restatement of the original idea |
| `debate_winner` | Alpha / Beta / Draw + one-sentence reason |
| `idea_score` | X / 10 with justification |
| `survived` | 2–3 bullet points of what held up logically and practically |
| `didnt_survive` | 2–3 bullet points of what was exposed as weak |
| `industrial_potential` | Industry, who builds it, realistic scale |
| `best_version` | A refined, polished version of the original idea (3–5 sentences) |
| `final_call` | **GO** / **MODIFY** / **ABANDON** + one unambiguous sentence |

**Rules:** Never inflates scores to be kind. Never introduces arguments not raised in debate. The "best version" is mandatory — even for weak ideas.

---

## 🔄 How the Orchestration Works (`ORCHESTRATION.md`)

The debate runs as **7 sequential API calls** in this exact order:

```
User submits idea
       ↓
[Step 1] Silent idea intake — extracts core claim, domain, and goal
       ↓
[Step 2] Alpha — Round 1 (opening argument)
       ↓
[Step 3] Beta   — Round 1 (execution counter)
       ↓
[Step 4] Alpha — Round 2 (goes deeper, responds to Beta)
       ↓
[Step 5] Beta   — Round 2 (anchors to real-world example/precedent)
       ↓
[Step 6] Alpha — Round 3 (final logical verdict, no hedging)
       ↓
[Step 7] Beta   — Round 3 (final execution verdict, no hedging)
       ↓
[Step 8] Judge  — Reads full transcript → returns structured JSON verdict
       ↓
Verdict card rendered to the UI
```

**Ground rules enforced across all agents:**
- No agent may skip a round or deliver an empty response
- No agent may agree with everything — productive tension is the point
- No agent may repeat the same argument twice — each round must go deeper
- Alpha never argues market dynamics; Beta never argues pure logic
- The Judge never introduces a new argument not raised in the debate
- Total output target: 800–1,200 words across all 6 arguments + verdict

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 (semantic, accessible) |
| Styling | Vanilla CSS (no frameworks) |
| Logic | Vanilla JavaScript (ES2022+, async/await) |
| Fonts | Space Grotesk, Syne, Space Mono (Google Fonts) |
| AI API | [OpenRouter](https://openrouter.ai) → routed to free-tier LLMs |
| Hosting | Any static file host (no server needed) |

---

## 🚀 Setup — Step by Step

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- A free [OpenRouter](https://openrouter.ai) account for the API key
- No Node.js, no package manager, no build step required

---

### Step 1 — Clone or Download the Project

**Option A — Clone with Git:**
```bash
git clone https://github.com/your-username/idea-hunter.git
cd idea-hunter
```

**Option B — Download manually:**
1. Click the green **Code** button on the GitHub repo page
2. Click **Download ZIP**
3. Extract the ZIP to any folder on your computer

---

### Step 2 — Get Your OpenRouter API Key

1. Go to [https://openrouter.ai](https://openrouter.ai) and create a free account
2. Navigate to **Keys** → **Create Key**
3. Copy the key — it starts with `sk-or-v1-...`
4. The free tier gives you access to free models — no credit card needed

---

### Step 3 — Add Your API Key to the App

Open `index.html` in any text editor (Notepad, VS Code, etc.) and find this line near the bottom of the `<script>` tag (around line 1526):

```js
const OR_KEY = 'sk-or-v1-your-key-here';
```

Replace the placeholder with your actual key:

```js
const OR_KEY = 'sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx';
```

Save the file.

> ⚠️ **Security note:** This key is embedded in the frontend and visible to anyone who inspects your page source. For a public deployment, route API calls through a backend proxy instead. For local/personal use, this is fine.

---

### Step 4 — (Optional) Choose a Specific AI Model

By default the app uses `openrouter/free` which automatically routes to a free-tier model. You can pin a specific model if you want consistent behavior.

Find this line in `index.html`:

```js
const OR_MODEL = 'openrouter/free';
```

Replace it with any model slug from [openrouter.ai/models](https://openrouter.ai/models). Free examples:

```js
const OR_MODEL = 'mistralai/mistral-7b-instruct:free';
const OR_MODEL = 'meta-llama/llama-3-8b-instruct:free';
const OR_MODEL = 'google/gemma-2-9b-it:free';
```

---

### Step 5 — Open the App

Since this is a pure HTML file, you don't need a server. Just:

1. **Double-click `index.html`** — it opens directly in your browser
2. Or drag-and-drop the file into a browser window

The app runs entirely in your browser. No data is sent anywhere except to the OpenRouter API.

---

### Step 6 — Use the App

1. The page loads with the animated **IDEA HUNTER** hero heading
2. Scroll down (or click the scroll hint) to reach the idea input box
3. Type your idea in the textarea — anything from a single sentence to a full paragraph
4. Click the **mAgIc** button to activate the three minds
5. Watch the loading overlay as each agent takes its turn (status messages update per call)
6. The verdict card appears with the full structured result
7. Hit **← throw another idea** to reset and start over

---

## 🎨 UI Features

| Feature | Description |
|---|---|
| Starfield | 200 procedurally animated stars in the background |
| Etheral Shadow | Animated SVG displacement filter blob in cosmic pink |
| Grain texture | Subtle SVG noise layer over the whole page |
| Hero scramble | "IDEA HUNTER" title runs a two-phase character scramble animation on load |
| Glassmorphism input | `backdrop-filter` blur + pink border + animated corner sparkles on focus |
| Animated button | Letter wave + hover glow + active press effects on the Magic button |
| Sliding pill loader | Custom pink pill loader animates while all 7 API calls are in progress |
| Scroll-to-top | Animated hover-slide back-to-top button in the bottom-right corner |
| Verdict card | Structured result with color-coded score pill and GO/MODIFY/ABANDON pill |
| Responsive | Fully works on mobile — title and cards reflow at 600px breakpoint |

---

## 📁 File Reference

### `index.html`
The entire working application. Contains:
- All CSS (embedded `<style>` block, ~1,200 lines)
- All HTML markup (semantic, ARIA-labeled)
- All JavaScript (embedded `<script>` block):
  - `specialTextInit()` — hero title scramble animation
  - `buildStarfield()` — procedural starfield
  - `etherealShadowAnimation()` — animated SVG hue rotation
  - `buildParticles()` — loading overlay floating particles
  - `callAI()` — generic OpenRouter fetch wrapper
  - `handleMagic()` — main 7-step orchestration function
  - `renderResult()` — verdict card HTML builder
  - `renderError()` — error state renderer
  - `esc()` — HTML escape utility

### `ALPHA.md`
System prompt definition for the Alpha agent. Describes personality, core thinking framework, debate behavior per round, output format, and absolute rules.

### `BETA.md`
System prompt definition for the Beta agent. Describes personality, core thinking framework, debate behavior per round, output format, and absolute rules.

### `JUDGE.md`
System prompt definition for the Judge agent. Describes the four lenses, the exact verdict format, and strict rules (no score inflation, no new arguments, mandatory best-version section).

### `ORCHESTRATION.md`
The master protocol document. Defines all 6 steps of the pipeline from idea intake through judge verdict. Specifies exactly what each agent receives as input per round and the exact output format required. Also defines global ground rules for all agents.

---

## 🔧 Customization

### Change the color palette
All colors are defined as CSS variables at the top of the `<style>` block:
```css
:root {
  --void: #0a0a0e;       /* Page background */
  --pink: #ff90e8;       /* Primary accent */
  --mint: #23a094;       /* Secondary accent */
  --coral: #fb5132;      /* Tertiary */
  --offwhite: #e8e4d9;   /* Body text */
}
```

### Change debate length
Each agent call uses `max_tokens: 400`. Increase this to allow longer arguments. The Judge call uses `max_tokens: 1000`.

### Change model temperature
The `callAI()` function uses `temperature: 0.8`. Lower this (e.g. `0.4`) for more consistent, conservative responses. Raise it for more creative and unpredictable debates.

### Swap agent personalities
Edit `ALPHA.md`, `BETA.md`, or `JUDGE.md` to redefine the agents, then update the corresponding `SYS_ALPHA`, `SYS_BETA`, and `SYS_JUDGE` constants in `index.html` to match.

---

## 🛡️ Limitations & Known Issues

- **API key exposure:** The key is visible in page source. Do not deploy this publicly with a paid key — use a backend proxy for production.
- **Free model variability:** `openrouter/free` routes to whichever free model is available. Different models have different instruction-following quality. If the Judge returns malformed JSON, the app shows an error — just retry.
- **No conversation history:** Each idea is an independent 7-call session. There is no memory across submissions.
- **Rate limits:** Free-tier OpenRouter models have rate limits. If multiple calls fail, wait a minute and retry.

---

## 📄 License

MIT — do whatever you want with it.

---

## 🙏 Credits

- UI aesthetic inspired by [planetono.space](https://planetono.space)
- Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [Syne](https://fonts.google.com/specimen/Syne), [Space Mono](https://fonts.google.com/specimen/Space+Mono) via Google Fonts
- AI routing via [OpenRouter](https://openrouter.ai)
- Etheral shadow technique adapted from Framer community
