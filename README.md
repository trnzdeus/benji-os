# Benji OS

**A concept for an AI-assisted Enterprise Account Management (EAM) system: a purpose-built account record, plus a silent companion that listens on customer calls and keeps that record up to date.**

> Independent concept project. **All companies, people, products and figures are fictional**, and no real customer data is used.

**Live site:** `https://YOUR-USERNAME.github.io/REPO-NAME/`

## What's here

| Page | What it is |
|---|---|
| [`/`](index.html) | **Case study.** The problem, my role, the five-layer architecture, key design choices, and what's built versus proposed. A two-minute read. |
| [`/benji-os/`](benji-os/) | **Interactive prototype.** Sign in as a technician, governance lead or manager and explore a sample account: My day, journey gates, blockers, licence estate, ontology and programme scorecard. |

## The idea in brief

Enterprise Account Management is a structured programme for growing relationships with a company's largest customers. Each account moves through six stages (Enter, Retain, Adopt, Seed, Convert, Advocate), gated by evidence and measured by 30 KPIs. Most of that evidence never reaches a CRM.

Benji OS keeps one record shaped around that journey. A companion drafts call notes and facts from conversations, and **nothing counts until a person confirms it**. Every field shows where it came from, and the system only reads from existing tools.

## My role

Concept, product and interface design. A teammate designed the data structure. The prototype was built by directing Claude.

## Tech

Static HTML, CSS and vanilla JavaScript: no build step, no dependencies beyond Google Fonts. All data is embedded sample data. Hosted on GitHub Pages.

```bash
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
cd REPO-NAME && python3 -m http.server 8000   # then open http://localhost:8000
```
