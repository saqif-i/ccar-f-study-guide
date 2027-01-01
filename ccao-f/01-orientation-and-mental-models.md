# Volume 1: Exam Orientation and Core Mental Models

**Claude Certified Associate, Foundations (CCAO-F)**
Study notes: 70 questions (60 scored), 120 minutes, scaled pass mark 720/1000.
Part of a 7-volume series, with a separate [cheat sheet](cheat-sheet.md).

---

## What is in this volume

This volume does two jobs. It explains what the exam is and how it is scored, so you prepare for the right thing. Then it teaches seven mental models that run through all six domains. Most scenario questions can be reasoned out from these, even when a product detail is unfamiliar.

| Part | Covers |
|---|---|
| **A** | The exam itself: who it is for, format, scoring, domains and a method for reading questions |
| **B** | The seven core mental models |
| **C** | Essential vocabulary |
| **D** | The domain map and a study order |

Each self-check has brief answers directly beneath it. Try the questions first.

---

## Part A: The Exam Itself

### A1. What the credential is

The Associate exam is for professionals who use Claude in their daily work: analysts, project managers, operations leads, marketing, communications, HR and education staff, consultants, and anyone helping a team adopt Claude. It assumes you work in claude.ai regularly and can build a Project.

It does not test coding. It tests **judgement**: can you brief Claude well, tell whether the result is safe to use, choose the right feature, design a sensible workflow, keep a Project healthy, and protect people's data?

> **Not the Architect exam.** CCAR-F covers designing and building systems on Claude: agent loops, MCP servers, Claude Code. CCAO-F covers using Claude well as a professional. Some ideas carry over, such as not trusting a model's own confidence, but the questions are about different work.

### A2. Format and logistics

| Attribute | Detail |
|---|---|
| Exam code | CCAO-F |
| Items | 70: 60 scored, plus 10 unscored items that are not identified |
| Item type | Scenario-based multiple choice. Each item states how many responses to select, so read that line before answering. The three sample questions have four options (A to D) |
| Materials | No notes, books or other study materials, and a clear workspace |
| Time limit | 120 minutes, or a little over 100 seconds per item |
| Passing score | Scaled 720 on a 100 to 1,000 range |
| Delivery | Proctored through Pearson VUE, online or at a test centre |
| Fee | US$99 |
| Prerequisites | None. Regular hands-on use is recommended |
| Validity | 12 months, with a free non-proctored assessment if you renew on time |
| Retakes | Wait 14 days after the first fail, 30 after the second, 90 after the third. Up to four attempts in a rolling 12 months, with the fee each time |
| Rescheduling | Up to 1 hour before an online exam, or 48 hours before a test-centre exam |

These details come from version 1.1 of the official exam guide, effective 7 December 2026.

> **Check the date on any other material you use.** Before 7 December 2026 this exam had 60 questions and seven domains, one of which was Troubleshooting and Optimization. A guide or practice test that lists seven domains is out of date. The skills still matter, but the weights and the structure have changed.

> **Verify before you pay.** Confirm the fee, booking route and policies on Anthropic's certification page before registering.

### A3. How scoring works

The pass mark is a **scaled score**, not a percentage. 720 does not mean 72 percent correct. The exam is criterion-referenced, so you are measured against a fixed standard and not against other candidates.

Your report shows pass or fail, your scaled score, and the percentage correct in each domain. The domain percentages are there for information. Only the total decides the result, so there is no separate pass mark per domain.

Two practical consequences:

- **You cannot tell which 10 items are unscored.** Treat every question as if it counts, and do not let one strange item shake you.
- **The guide does not mention a penalty for wrong answers.** Answer everything.

### A4. The domain blueprint

| # | Domain | Weight | Scored items (approx.) | Volume |
|---|---|---|---|---|
| 1 | **Task Definition and Prompting** | 15% | 9 | 2 |
| 2 | **Output Evaluation and Quality Control** | 20% | 12 | 3 |
| 3 | **Capability, Model, and Context Selection** | 15% | 9 | 4 |
| 4 | **Workflow Design and Integration** | 18% | 11 | 5 |
| 5 | **Configuration and Knowledge Management** | 15% | 9 | 6 |
| 6 | **Responsible Use, Data Protection, and Governance** | 17% | 10 | 7 |

The item counts are simple arithmetic on 60 scored items, not figures from the guide.

The weights are fairly even, so no domain can be skipped. Evaluation is the largest, and together with Responsible Use it makes up 37 percent of the exam. Prompting, which most people study first and longest, is only 15 percent.

### A5. A method for reading a question

1. **Find the actual problem.** Is it a weak prompt, an unverified output, the wrong feature, a badly split workflow, a stale configuration or a data risk? That usually tells you which domain you are in.
2. **Mark the constraints.** Look for the audience, the stakes, who sees the result, what has already been tried, and what kind of data is involved.
3. **Look at the order of events.** Many wrong answers do the right thing too late, such as anonymising data after uploading it.
4. **Eliminate by asking what each option leaves unsolved.** A wrong option is often a real feature that addresses a different problem.
5. **Choose the option that fixes the cause with the least collateral damage.** Be wary of options that delete everything, rebuild everything or ban the tool.

### A6. How wrong answers are built

The official guide includes three sample questions with explanations. Their wrong options fall into a few recognisable patterns:

| Pattern | What it looks like |
|---|---|
| **Wrong layer** | Changing the model or the formatting when the source document is out of date |
| **Wrong control** | Using incognito to solve a disclosure problem, when incognito only affects history and memory |
| **Wrong order** | Uploading confidential data, then asking Claude to anonymise it |
| **False assurance** | Trusting citations because they are there, or asking Claude to confirm its own work |
| **Overcorrection** | Removing every specific from a report, useful and supported ones included |

These five come up again throughout the volumes. If you can name the pattern, you can usually discard the option.

### Self-check: Part A

1. Does 720 mean you need 72 percent correct?
2. A practice test lists seven domains, including Troubleshooting. What does that tell you?
3. You are running out of time with five questions left. What should you do?

<details>
<summary><b>Brief answers</b></summary>

1. No. It is a scaled score against a fixed standard.
2. It was written for the exam used before 7 December 2026. Use it for practice, not as a map of the current blueprint.
3. Answer all five. The guide mentions no penalty for wrong answers, and you cannot tell which items are scored.

</details>

---

## Part B: The Seven Core Mental Models

### B1. Claude knows only what you give it

**Principle.** Claude does not know your client, your house style, last week's decision or why the task matters, unless that information is in the prompt, the Project, memory, a connected source or the conversation.

**How it shows up.** An output is generic, aimed at the wrong reader or missing an obvious constraint. The tempting answer is a stronger model. The right answer is usually the missing context.

### B2. Fluent is not the same as true

**Principle.** Claude writes wrong statements as smoothly as right ones. Polish, confidence and a neat list of references tell you nothing about accuracy.

**How it shows up.** A report contains precise figures or citations. The right answer checks them against the original sources. Asking Claude whether it is sure is not independent verification.

### B3. Match the scrutiny to the stakes

**Principle.** Review effort should follow the cost of being wrong, who will see the work, and whether the action can be undone. A brainstorm needs a glance. A figure going to a regulator needs a qualified person.

**How it shows up.** Options range from "send it as it is" to "have everything reviewed by a committee". The right one is proportionate to the situation described.

### B4. Use the simplest feature that fully meets the need

**Principle.** Chat, Projects, Skills, connectors, Research, code execution and artifacts each solve a different problem. Choose by need, not by how impressive the feature sounds.

**How it shows up.** A one-off question does not need a Project. Totals across 40,000 rows need code execution, not a careful prompt.

### B5. People stay accountable

**Principle.** Claude can draft, analyse and recommend. Responsibility for the result stays with a person. Decisions that are irreversible, high stakes or about someone's life and livelihood need real human judgement.

**How it shows up.** An efficient-sounding option lets Claude send, decide or approve with nobody checking. That is over-delegation.

### B6. Fix the layer that is broken

**Principle.** An output is shaped by several layers: the prompt, the standing instructions, the knowledge files, Skills, memory, the model, and the conversation so far. Find which one caused the problem before changing anything.

**How it shows up.** Quality has dropped and the options each change a different layer. The evidence in the scenario points to one of them. Ask what changed, and what the symptom looks like.

### B7. Protect data before it moves

**Principle.** Decide what data is allowed, and remove what is not needed, **before** uploading. Once sensitive data has been shared, later controls cannot undo the disclosure.

**How it shows up.** Options offer incognito, restricted sharing or later clean-up. They are real controls, but for other problems. Minimise first.

### Self-check: Part B

1. A draft reads well and cites six studies. Which model applies, and what do you do?
2. A Project that worked for months now quotes last year's prices. Which model applies?
3. A colleague wants to upload a staff survey with names and delete the chat afterwards. What is wrong with that?

<details>
<summary><b>Brief answers</b></summary>

1. B2. Open the sources and confirm they exist and support the claims.
2. B6. The symptom points to the knowledge layer, so look for an outdated price list first.
3. B7. The data has already been disclosed by the time the chat is deleted. Remove the names first, and check policy allows the use.

</details>

---

## Part C: Essential Vocabulary

| Term | Meaning |
|---|---|
| **Project** | A workspace with its own instructions, knowledge files, chats and memory |
| **Project instructions** | Standing guidance applied to every chat in that Project |
| **Project knowledge** | Files Claude can draw on in every chat in that Project |
| **Skill** | A packaged procedure, sometimes with scripts and templates, that Claude loads only when it is relevant |
| **Connector** | A link to another service, such as Google Drive or Gmail, that lets Claude read from it and sometimes act in it |
| **Artifact** | A standalone output, such as a document, deck or small tool, that opens beside the chat and can be edited and shared |
| **Code execution** | Claude running real code in a sandbox, for exact calculations, data analysis and file creation |
| **Research** | A mode that runs many connected searches across the web and your connected tools |
| **Memory** | Saved notes about you and your work that Claude can use in later chats |
| **Incognito chat** | A chat kept out of your history and out of memory. It is not a data-protection shield |
| **Effort** | A setting for how thorough Claude is. Higher effort takes longer and uses more of your allowance |
| **Context window** | Everything Claude can take into account at once. It is finite |
| **Hallucination** | Content that sounds plausible but is invented or unsupported |
| **Fitness for purpose** | Whether an output suits its actual use and audience, beyond being correct |
| **Human in the loop** | A qualified person who reviews the output and has the authority to change it |

### The 4Ds

The official guide recommends Anthropic's AI Fluency Framework as preparation. It describes four competencies:

| Competency | In short | Where it appears most |
|---|---|---|
| **Delegation** | Deciding whether, when and how to use AI | Domains 3 and 4 |
| **Description** | Explaining your goals clearly enough to get useful results | Domains 1 and 5 |
| **Discernment** | Judging how good the output really is | Domain 2 |
| **Diligence** | Taking responsibility for what you do with AI | Domain 6 |

It also names three ways of working with AI: **automation** (AI carries out a defined task), **augmentation** (you and the AI think together) and **agency** (you set AI up to act on your behalf later).

The mapping to domains in the last column is this guide's reading, not Anthropic's.

---

## Part D: The Domain Map

The domains follow the life of a piece of work:

1. **Brief it** (Domain 1, Volume 2)
2. **Check it** (Domain 2, Volume 3)
3. **Use the right tool for it** (Domain 3, Volume 4)
4. **Build it into a process** (Domain 4, Volume 5)
5. **Keep the setup healthy** (Domain 5, Volume 6)
6. **Make sure it should be done at all, and safely** (Domain 6, Volume 7)

**A suggested order.** Read Volumes 1 to 7 in sequence if you have time. If you are short of it, read Volume 3 first, then 5 and 7, since those three cover 55 percent of the exam. Whatever you choose, practise in claude.ai as you go. Build a Project, add a file, replace it, try an incognito chat, and run one analysis with code execution. Questions about these features are much easier once you have used them.

> ### The one-sentence summary of the whole exam
>
> **Give Claude the context it needs, verify in proportion to the stakes, fix the layer that is actually broken, protect data before it moves, and keep a person accountable for the result.**

---

**Next:** [Volume 2](02-task-definition-and-prompting.md) covers Domain 1: building a strong prompt, breaking large work into stages, and diagnosing a prompt that is not working.
