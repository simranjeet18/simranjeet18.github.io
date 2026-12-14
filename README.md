# Simranjeet Singh — AI that earns its place

**Live site: [simranjeet18.github.io](https://simranjeet18.github.io)** · [LinkedIn](https://www.linkedin.com/in/sjsingh1809)

I lead an applied AI team that builds LLM agents and ML systems, and I hold every one of them to a simple rule: it goes live only when it beats the baseline. This repo is my personal site. It tells that story as a scroll-driven 3D scene, and it includes a small agent you can question about my work.

![Hero: "AI that earns its place." with the Ask my agent prompt](docs/preview-hero.jpg)

## What's on the page

**A career told in particles.** About 16,000 points, rendered live with Three.js, reshape as you scroll. Each shape is one chapter:

| Chapter | Shape | What it shows |
|---|---|---|
| Start | A cloud of noise | Most AI is noise |
| 2018, engineer | Stacked modules | Shipping production software |
| 2021, forecasting | History, then a widening forecast band | Demand forecasting at Fractal |
| 2023, results | Old way vs. model, three column pairs | ~6% profit uplift, 1.5× high-value users, −40% notification spend at MakeMyTrip |
| The bar | A ring most points can't pass | How I decide what ships |
| How I build agents | A live agent graph with packets flowing between nodes | Plan → retrieve / tools → evaluate → human review → answer |
| Now | Eight clusters around a core | Leading a team of 8 |

![The agent graph chapter](docs/preview-agents.jpg)

**An agent you can question.** Ask about my agents, results, leadership or stack from the hero box, or press `⌘K` / `Ctrl+K` anywhere. Each answer shows the agent's steps as they run.

![The agent answering with a visible trace](docs/preview-agent-chat.jpg)

## How the agent works

It's deliberately small, and it follows the same rules I apply to production agents:

1. **Plan:** it reads the question.
2. **Guardrail:** it declines compensation, personal details and anything confidential about an employer.
3. **Retrieve:** it scores the question against a set of verified facts, weighting rarer words higher (IDF), and requires at least half of the question to be covered.
4. **Evaluate:** it answers only when a source clears the bar. Otherwise it says *"I don't know yet"* instead of guessing.
5. **Trace:** every step is shown with its timing, and every answer links to its source chapter.

It runs entirely in the browser. No API keys, no server, and nothing the visitor types leaves the page. It is not a language model, and it says so if you ask.

## Run it locally

No build step. Everything is in one `index.html`, and Three.js loads from jsDelivr.

```bash
git clone https://github.com/simranjeet18/simranjeet18.github.io
cd simranjeet18.github.io
python3 -m http.server 8000   # then open http://localhost:8000
```

## Editing

- **The agent's facts** live in the `KB` array in `index.html`. Each entry has keywords (`k`), an answer (`a`), a source label (`src`) and an optional chapter to jump to (`go`).
- **Blocked topics** are the `BLOCK` pattern just below it.
- **The 3D shapes** are built in the module script (`S0`–`S5`, `SG` for the agent graph, `S7` for the monogram). Camera positions per chapter are in `camK`.

## Built with

Three.js (WebGL, custom point shader) · vanilla JavaScript · Bricolage Grotesque and JetBrains Mono · GitHub Pages. The site respects `prefers-reduced-motion`, works with a keyboard, and lays out for phones.
