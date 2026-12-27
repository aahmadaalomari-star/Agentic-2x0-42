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