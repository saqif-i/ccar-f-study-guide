# CCAO-F Cheat Sheet

**Claude Certified Associate, Foundations.** For final review. The exam is proctored and notes are not allowed, so use this beforehand.
Full explanations are in the [seven volumes](README.md).

---

## The exam

| | |
|---|---|
| **Items** | 70 scenario-based multiple choice: 60 scored, 10 unscored and not identified. Each item says how many responses to select |
| **Time** | 120 minutes, just over 100 seconds each |
| **Pass** | Scaled 720 out of 1,000 (not 72%) |
| **Fee / validity** | US$99 / 12 months |
| **Retakes** | Wait 14, then 30, then 90 days. Four attempts in 12 months |

| Domain | Weight |
|---|---|
| 1. Task Definition and Prompting | 15% |
| **2. Output Evaluation and Quality Control** | **20%** |
| 3. Capability, Model, and Context Selection | 15% |
| 4. Workflow Design and Integration | 18% |
| 5. Configuration and Knowledge Management | 15% |
| 6. Responsible Use, Data Protection, and Governance | 17% |

---

## Seven rules that answer most questions

1. **Claude knows only what you give it.** Generic output means missing context.
2. **Fluent is not the same as true.** Check against the source.
3. **Match the scrutiny to the stakes.** Neither none, nor maximum for everything.
4. **Use the simplest feature that fully meets the need.**
5. **People stay accountable.** Irreversible or high-stakes means a person decides.
6. **Fix the layer that is broken.** Ask what changed.
7. **Protect data before it moves.** Minimise, de-identify, then upload.

## Five kinds of wrong answer

| Pattern | Example |
|---|---|
| **Wrong layer** | A better model for an outdated file |
| **Wrong control** | Incognito for a disclosure problem |
| **Wrong order** | Upload first, anonymise afterwards |
| **False assurance** | "It has citations", "Claude confirmed it" |
| **Overcorrection** | Delete everything, ban the tool, rebuild the Project |

---

## 1. Prompting

**Role + Context + Task + Output format.** Context is the one people forget.

| Symptom | Fix |
|---|---|
| Generic | Add audience, purpose, source material |
| Answers the wrong question | Reword the task, define terms |
| Wrong shape | Give a format, a limit or an example |
| Invented details | Supply the source, allow "not stated" |
| Thin towards the end | Split into stages |
| Wrong sums | Code execution |

- **Iterate** when it is mostly right. **Restart** when the chat is anchored or contradictory. **Change approach** when the method is wrong.
- Put a **checkpoint** wherever an error would spread, usually after facts are extracted.

## 2. Evaluation

**Criteria:** accuracy, completeness, relevance, fitness for purpose.

**Readiness:** ready / needs revision (Claude can fix it) / needs human correction (needs facts, judgement or authority that Claude lacks).

| Verifies | Does not verify |
|---|---|
| Opening the source and finding the claim | A citation being present |
| Comparing with the original data | "Are you sure?" |
| An expert or an official record | Getting the same answer twice |

- A source can be real and still not support the claim.
- After checking: **keep** what is supported, **fix** what is wrong, **remove or flag** what you cannot confirm.
- Review depth depends on **consequence, audience, reversibility, verifiability**.
- Escalate with the purpose, what was checked, what was not, and a specific question.

## 3. Choosing capability, model and context

| Need | Use |
|---|---|
| One-off task | Chat |
| Shared background across many chats | Project |
| Same procedure every time, anywhere | Skill |
| Data or actions in another tool | Connector |
| A quick current fact | Web search |
| A broad investigation with many sources | Research |
| Exact numbers, data files, charts | Code execution |
| A standalone output to edit or share | Artifact |
| Your preferences carried forward | Memory |

**Connector = access. Skill = method. Project = background.**

**Models:** Haiku (fast, high volume), Sonnet (balanced), Opus (complex work), Fable (hardest problems). **Effort** is a separate setting: higher is more thorough, slower and uses more allowance.

**Move up a tier** only for a reasoning shortfall on good inputs. A bigger model will not fix missing context, stale files, live data, arithmetic or the need for review.

**Long chat going wrong:** summarise, check the summary, restart. Save lasting results to a Project.

**Memory facts**
- Each Project has its own. Account memory also applies unless you turn it off for that Project.
- **Pause** keeps it. **Reset** deletes everything, for good.
- Deleting a chat does **not** delete memories made from it.

**Incognito facts**
- Not in history, not in memory, not used for training.
- Still kept for 30 days by default. Still in Team and Enterprise exports. Not available in Projects.

## 4. Workflows

**Deliverable stages:** requirements, research, analysis, synthesis, action plan, delivery. Verify at each step before building on it.

**Delegation criteria:** reversibility, stakes, judgement or empathy, accountability.

| AI-executed | Human-reviewed | Human-retained |
|---|---|---|
| Reversible, low stakes, clear rules | Leaves the organisation, or informs a decision | Irreversible, sensitive, or someone must own it |

- **Over-delegation:** no owner, rubber-stamp approvals, irreversible actions without a check.
- **Repeatable means:** defined inputs, defined output, scripted calculations, built-in checks, tested by a colleague.
- Team processes do **not** belong in one person's memory.
- **To stakeholders:** what it does, what it cannot reliably do, what people still do, a realistic result, and what happens when it fails. Offer a pilot.

## 5. Configuration

| Requirement | Layer |
|---|---|
| Only this time | Prompt |
| Every chat in this Project | Project instructions |
| Reference material | Project knowledge |
| Procedure or template | Skill |
| Everything you do | Account-wide instructions |

**Upload** stable, approved documents. **Connect** sources that change. Connectors inherit **your** permissions.

| Symptom | Check first |
|---|---|
| Good style, old facts | Knowledge files |
| Another client's details | Memory, mixed content |
| Tone or structure changed everywhere | Instructions |
| One document type changed | That Skill |
| Worse late in a long chat | Conversation context |
| Shallow reasoning, good inputs | Model or effort |

Two symptoms may need two fixes. Keep **one current version** of each file, and give the Project an owner.

## 6. Responsible use

**Classify:** appropriate / appropriate with safeguards / inappropriate. Write down why.

**High-risk recommendations about an individual** (legal, medical, financial, credit, insurance, housing, employment, education, benefits) need:
1. A **qualified person** who reviews and can change the result
2. **Disclosure** that AI was used

General information is not covered. External chatbots must say that they are AI.

**Data order:** allowed? → minimum needed → redact or anonymise → upload → clean up.

| Control | Solves |
|---|---|
| De-identify before upload | Disclosure |
| Restrict access | Visibility |
| Delete the chat | History, and storage within 30 days |
| Incognito | History and memory |
| Training setting | Future training use |

- Removing names is not enough if the role, place or date identifies someone.
- Team, Enterprise and API data is not used for training by default.
- Use work data only in the account your organisation approved.
- Third-party Skills and connectors: check who made it, what is in it and what it can access.

| Policy gap | Training gap |
|---|---|
| The rule is missing or unclear: **write it** | The rule is clear but unknown: **teach it** |

---

## In the exam

1. What is the real problem, and which domain is it?
2. Mark the audience, stakes, data and what has been tried.
3. Check the order of events in each option.
4. Ask what each option leaves unsolved.
5. Pick the proportionate fix for the cause.
6. Flag and move on after two minutes. Answer everything.

*Based on the official exam guide v1.1, effective 7 December 2026. Product details checked on 1 January 2027.*
