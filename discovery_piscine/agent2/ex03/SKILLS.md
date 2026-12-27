# SKILLS.md — Communications

## Persona Combination

**What worked, what conflicted, how Test C compares (3 sentences):**
Test A kept a strict structure but forced the job into a candidate template (it even wrote "NAME: Not applicable") and sounded dry, while Test B was engaging and full of personality but very long, with many free-form sections that an ATS could not parse reliably. The two files conflicted because the HR prompt controls the shape of the output and the journalist prompt pushes towards free, long storytelling. Test C combined both: it kept a fixed set of fields that is easy to scan and parse, and filled each field with the witty, human voice from my journalist persona, so it reads like a real posting instead of a legal notice.

**Which instruction the AI prioritized in Test C (1 sentence):**
The AI prioritized the structure: it kept every field in the exact order and stayed in plain text, and only applied the journalist style inside the space each field allowed.

---

## Instruction Hierarchy

**What changed and why hierarchy matters (2 sentences):**
In Step 1 the AI had to guess how to balance the 5-line limit and the engaging opening, so it invented its own layout and merged fields with "|", while in Step 2 the explicit PRIORITY RULE told it exactly what to sacrifice (a shorter hook) and what to protect (5 labeled lines with all required information). Making the hierarchy explicit matters because when two instructions conflict, the AI will always make a choice, and only a written rule guarantees it makes the same choice for every posting.

**Which instruction takes priority in a job posting, and why (1 sentence):**
Structure should take priority, because a posting that an ATS or a busy reader cannot scan is never seen or read, while style can still live inside a fixed structure.

---

## First Posting

**Why I chose that specific excerpt as style reference (1 sentence):**
I chose my persona description plus the real introduction the AI wrote in my voice in Agentic 0x0, because it is a concrete example of the exact tone I want (clear, practical, slightly witty, focused on real people) instead of a list of adjectives.

**How the style reference changed the output (2 sentences):**
With only a style description, the AI tends to use generic "engaging" phrases, while with a real excerpt it wrote concrete, active wording such as "Own the Next-Gen Data Pipeline" and "a hybrid rhythm that balances remote focus with on-site collaboration", which sounds like a person and not a template. The structure rule still came first, so the voice is more controlled than in Test B, but it is clearly more human than the HR-only version from Test A.

---

## Publish It

**What surprised me about how the AI handled the language change (2 sentences):**
The structure held perfectly in Arabic: every posting kept the same labeled lines in the same order, the technical names stayed in English as I asked, and the length limits were respected. What surprised me is that the voice did not travel as well as the structure: the Arabic versions became more formal, the small jokes like "keeps the coffee machine close enough" disappeared, and the AI even added an exclamation mark and left "ASAP" untranslated.

**3 tips for consistent content across very different inputs:**
1. Lock the structure with fixed labeled lines and an explicit priority rule: thanks to that, a technical role, a creative role and a management role all came out with the same sections in the same order, so they look like one company.
2. Give a real writing example instead of adjectives, and add a rule saying all postings are written by the same person: the three English titles ended up following the same pattern ("Role – Own/Shape..."), and every closing started with "Apply now to...".
3. Do not trust "never invent facts" on its own, especially for vague briefs: the management role had the least concrete brief, and the AI still invented "a fast-moving Parisian startup", so always reread the output and give the AI every fact you want it to use.