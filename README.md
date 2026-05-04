# Cold Email Sequences — Claude Code Skill

> A prompt engineering skill for Claude Code that writes high-performance B2B cold email sequences in French.

---

## What is this?

This is a **Claude Code skill** — a structured prompt file (`SKILL.md`) that turns Claude into a specialist copywriter for B2B outbound sequences.

Invoke it with `/cold-email-sequences` inside Claude Code and it guides you through a 4-step validated process to produce sequences targeting **10–25% reply rates** (top performers 2026, based on Instantly, Lemlist, Autobound, Belkins benchmarks).

---

## Features

- **4-step validated process** — each stage waits for your approval before moving forward
- **3 proven subject line strategies** — Problem Sniffing, Billboard, Signal-led
- **5 copywriting frameworks** — PAS, BAB, AIDA, SAS, Context-Insight-Question
- **Built-in anti-patterns checklist** — no AI tells, no spam triggers, no banned phrases
- **Variable-ready output** — `{{prenom}}`, `{{entreprise}}`, custom signals
- **Ice breaker prompt generator** — for ultra-personalized first lines via Clay or Claude
- **Optional DOCX export** — ready to deliver to clients

---

## Process overview

```
Inputs
  ↓
Step 0  →  Input validation (ICP, offer, proof)
  ↓
Step 1  →  Campaign direction           [your approval]
  ↓
Step 2  →  3 subject line options       [your approval]
  ↓
Step 3  →  Full body structure          [your approval]
  ↓
Step 4  →  Final copy (plain text)
  ↓
[on request]  DOCX export
```

---

## Installation (Claude Code)

### Option 1 — Copy the skill file

```bash
mkdir -p ~/.claude/skills/cold-email-sequences
curl -o ~/.claude/skills/cold-email-sequences/SKILL.md \
  https://raw.githubusercontent.com/TylianSailly/cold-email-sequences-skill/main/SKILL.md
```

### Option 2 — Clone the repo

```bash
git clone https://github.com/TylianSailly/cold-email-sequences-skill.git
cp -r cold-email-sequences-skill/. ~/.claude/skills/cold-email-sequences/
```

Then in Claude Code, invoke it with:

```
/cold-email-sequences
```

---

## Inputs required

| Input | Description |
|---|---|
| ICP | Target audience, pain points, sector, seniority |
| Offer | What your client sells, for whom, concrete result |
| Brief | Notes from the discovery call or design thinking session |
| Proof | Case studies, metrics, logos, testimonials |

Optional but useful: existing copy (LinkedIn posts, homepage), personalization signals (funding round, hiring, recent posts), available variables in your sequencing tool.

---

## Output format

Each sequence is delivered as plain text, ready to paste into Lemlist, Instantly, Salesloft, or any outbound tool:

- Subject line variants A/B for email 1
- Email body with `{{variables}}` in place
- Word count per email
- Framework used
- Variable table with sources
- Ice breaker prompt template
- QA checklist (verified before delivery)

---

## Copywriting rules enforced

| Rule | Why |
|---|---|
| Never start with "I" / "Je" | Documented suppression trigger (Sendspark 2026) |
| No email > 125 words | Reply rate halves above this threshold |
| No Calendly link in email 1 | 3.4x reply rate drop |
| No em dash (—) | Documented AI signal |
| Them/us ratio ≥ 3:1 | Core principle of buyer-centric copy |
| One CTA per email | Decision friction kills replies |
| Specific, verifiable first line | Generic openers = immediate delete |

---

## References folder

The `references/` directory (not included here) contains the internal knowledge base used by the skill:

| File | Content |
|---|---|
| `best-practices.md` | 2026 benchmark condensed rules |
| `frameworks.md` | PAS, BAB, AIDA, SAS, Context-Insight-Question with examples |
| `strategies-objet.md` | 3 subject line strategies in detail |
| `exemples-sequences.md` | 6 reference sequences with analysis |
| `icebreaker-prompt-template.md` | Prompt template for AI-generated first lines |
| `checklist-inputs.md` | Pre-flight checklist before starting |

---

## Author

Built by [Tylian Sailly](https://github.com/TylianSailly) — B2B outbound consultant and Claude Code power user.

This skill is part of a broader sales automation toolkit built on top of Claude Code's agent skills system.

---

## License

MIT — use freely, modify for your own ICP and offer.
