# becoming_karpathy

A field guide to **how Andrej Karpathy thinks** — built as a small, static, offline HTML site.

Not his biography. Not a reading list. This is a teardown of the *cognition*: the small set of
repeatable mental moves behind his research, his teaching, and his worldview — reconstructed from
his own primary sources (blogs, talks, repos, interviews) and turned into something you can
practice.

> The goal isn't to know what he knows. It's to run the loop he runs.

---

## How to read it

Open **`index.html`** in any browser. No build step, no server, no dependencies — just HTML and one
CSS file. Works offline (web fonts load from Google Fonts when online, with system-font fallbacks).

Suggested order:

1. **`index.html`** — the premise + the twelve primitives in one screen.
2. **`mental-os.html`** — the spine: the eight cross-cutting cognitive primitives, each with its
   mechanism and a drill.
3. **`how-he-learns.html`** — the most copyable part of him, as an 8-move protocol you can run this
   week.
4. **`problem-finding.html`** — taste and the outer loop: how he decides *what* to work on.
5. **`debugging-and-craft.html`** — his empirical method ("A Recipe for Training Neural Networks")
   and the build-from-scratch ladder. The technical case study.
6. **`ai-worldview.html`** — his mental models of AI (Software 1.0→3.0, the LLM OS, ghosts-not-
   animals, the march of nines) shown as *outputs* of the primitives.
7. **`sources.html`** — every blog, talk, repo, and quote, linked. Plus a misattribution watch.

## Files

```
index.html               hub / front door
mental-os.html           the spine — 8 cross-cutting primitives
how-he-learns.html       his learning method, as a weekly protocol
problem-finding.html     taste & the outer loop
debugging-and-craft.html the Recipe + build-from-scratch ladder (technical)
ai-worldview.html        his mental models of AI
sources.html             primary sources & quote vault
styles.css               the shared design system (every page inherits this)
```

## Design principles (it practices what it preaches)

- **Compression over completeness.** Each idea is reduced to its smallest faithful form, the way he
  reduces GPT to 300 lines.
- **Mechanism, then practice.** Every primitive gets a *why it works* (first principles) and an
  *install this* (how to drill it). Insight without a rep is just entertainment.
- **Verbatim or flagged.** Every quotation is exact and linked to a primary source. Where the
  internet misattributes a line to him, `sources.html` says so.
- **Rich static, no JavaScript.** Diagrams are inline SVG; nothing runs. It loads instantly and will
  still work in ten years.

## Fidelity

All quotes were gathered from primary sources and verified verbatim. Known traps are handled
explicitly:

- *"It's not your fault but it is your responsibility"* is **not** Karpathy (Pratchett / Stoic
  origin).
- *"You can outsource your thinking but you can't outsource your understanding"* was **amplified**
  by him but originates with Brian Halligan.
- The "honeymoon phase of a project" is a real recurring sentiment but is treated as a **paraphrase**,
  not a quote.

## Status & roadmap

This is the **strong core** (hub + five flagship rooms + sources). It's designed to grow. Natural
next expansions:

- A deeper **technical curriculum** mirroring *Neural Networks: Zero to Hero* (backprop → makemore →
  GPT → tokenizer), as worked case studies.
- A **practice lab**: spaced drills and project prompts for each primitive.
- **Career-as-case-study** pages (CS231n, Tesla Autopilot, OpenAI, Eureka Labs) reverse-engineered
  through the primitives.
- His **timeline of predictions**, scored against what happened.

It's a living document — corrections and better sources make it sharper.

---

*Built from Karpathy's own words. Go read the originals: [karpathy.ai](https://karpathy.ai/).*
