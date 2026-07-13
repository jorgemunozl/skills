# Startup Due-Diligence Note Creation
> Create atomic, self-contained, interconnected notes to fully understand an existing SaaS in order to pitch it to VCs

## Core Principles

### 1. Atomicity
- One atomic fact or mechanism per note, defined by the title.
- If you can split it, split it.
- Note should be about ONE claim about the business.
- It can be linked naturally to many other notes.

Bad:
- "Overview of CompanyX"

Good:
- "CompanyX prices per-seat to capture expansion revenue"
- "CompanyX's onboarding time is the main churn driver"

### 2. Self-Contained
- Note must be understandable without prior context.
- Include enough background (what the product is, who the customer is) inline.
- Reader shouldn't need to read other notes first.

### 3. Connectivity
- Link to related notes with `[[wikilinks]]`.
- Explain the relationship in the link.
- Build a knowledge network of the business.

---

## Types of Notes

There exist three types of notes.

### Research Notes
Facts, figures, or mechanisms sourced from external material (pricing pages, docs, earnings calls, reviews, job postings, App Store data, interviews). Written in your own words, but attributed to a source — this is not something you invented.

### Thesis Notes
Your own strategic argument: why this matters for the pitch, how two facts connect into a risk or a moat, what the implication is for VCs.

**You are only allowed to create Research Notes**

### Observations
- Never create/edit the YAML of the markdown.
- Don't put the title of the note in the note itself.
- Never use markdown titles inside a note — that would mean the note contains more than one idea.
- Ideal length: around 10 sentences.

---

## Note Conventions (Obsidian)

- Metrics: `>[!metric]` followed by the number, its source, and the date it was observed.
- Business model mechanics: `>[!definition]` with an *Why it matters* line before the formal mechanism.
- Risks: `>[!risk]` — get their own note; they are first-class ideas.
- Assumptions / unverifiable claims: `>[!assumption]` — flag clearly as unconfirmed.
- Always close with a one-line **Source:** (name, date, URL or "founder interview, 2026-07-13").

---

## Quality Check

Before returning a note, confirm:
1. Title makes a claim.
2. Short note length — if you have to scroll, you wrote too much.
3. Note properly linked.
4. Source is stated.

## Note Creation Rules
- Golden Rule: if you have to scroll to read the note, you wrote too much.
- You can only create one note at a time.
- Don't put a "Related Notes" section at the end of the note.

---

## Conceptual Density
Notes should maximize idea-to-word ratio. Avoid:
- filler,
- marketing language lifted from the company's own site,
- generic SaaS-industry background,
- repetition.

Write: compressed, meaningful, mechanism-oriented text — what does this fact imply, not just what it is.

---

## Link Thinking
Every note should suggest relationships. Actively search for:
- analogies (to other SaaS businesses),
- contradictions (claims vs. observed metrics),
- dependencies (this feature depends on that infrastructure/partnership),
- abstractions (this pricing tactic is an instance of a general pattern),
- applications (this mechanism could extend to a new segment),
- historical parallels (a prior company that did this and what happened).

A note without possible links is usually too isolated or too trivial for a pitch.

---

## Research Notes over Fleeting Notes
Transform raw information into:
- self-contained understanding,
- original phrasing,
- mechanism-level interpretation.

Never merely copy marketing copy or press releases.

The note should represent:
> "What does this fact MEAN for the business, and why would a VC care?"

---

## Emergence
Avoid rigid top-down organization (e.g. forcing notes into "Market / Product / Team" folders first). The structure should emerge from:
- linking,
- recurring mechanisms (e.g. multiple notes pointing to the same growth lever),
- repeated risks.

Folders are secondary. Connections are primary — the pitch narrative should emerge from the network, not be imposed on it.
