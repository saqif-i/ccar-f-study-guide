# Volume 4: Capability, Model, and Context Selection

**Domain 3 of 6 · 15% of the exam**
Mental models in play: **B4** (use the simplest feature that fully meets the need) and **B1** (Claude knows only what you give it).

---

## What is in this volume

| Part | Official objective |
|---|---|
| **A** | Capability Selection |
| **B** | Model and Effort Selection |
| **C** | Context and Memory Management |
| **D** | Scenario practice |

> **This is the fastest-moving domain.** Features, plan limits and model names change often. The facts here were checked against Anthropic's help centre on 1 January 2027. Learn the reasons behind each choice first, because those last longer than the details.

---

## Part A: Capability Selection

### A1. What each capability is for

| Capability | Use it when | Not the right fit when |
|---|---|---|
| **Chat** | The task is one-off and self-contained | You keep pasting in the same background |
| **Project** | Ongoing work shares instructions and files | It is a single quick question |
| **Artifact** | You want a standalone output to edit, reuse or share | You need a one-line answer |
| **Web search** | You need a current fact or two | The question needs many sources compared |
| **Research** | You need a broad, multi-source investigation | You need one quick fact, or all the material is already in your hands |
| **Code execution** | You need exact calculation, data analysis, charts or files | The task is purely writing |
| **Skill** | A procedure must be followed the same way every time | It is background information, not a procedure |
| **Connector** | The information or action lives in another tool | One stable file is all you need |
| **Memory** | Claude should carry your preferences and context forward | The facts must be exact, shared with a team, or kept apart |

### A2. The distinctions people mix up

**Project or Skill?** A Project holds *what Claude should know* for a body of work, and applies to chats inside it. A Skill holds *how to do a particular task*. It loads only when it is relevant, and works across Claude. If ten Projects need the same report format, that format belongs in a Skill.

**Skill or connector?** A connector gives **access** to a tool or its data. A Skill gives the **method**. Producing a weekly report from live CRM data may need both.

**Web search or Research?** Search answers a question. Research investigates one, running many searches that build on each other. It uses your allowance faster, so save it for questions that deserve it. It is available on paid plans and needs web search to be on.

**Memory or Project knowledge?** Memory is a set of notes that Claude maintains. Project knowledge is a set of files that you control. Anything authoritative, such as a price list or a policy, belongs in a file.

### A3. Combining capabilities

Real tasks often need two or three. The objective asks for the combination that fits best.

> **Example.** Each month a team turns survey exports into a branded slide deck. That calls for a **Project** (background and audience), **code execution** (the statistics) and a **Skill** (the deck format). Research adds nothing, because the data is already there.

> **Likely trap.** The option that switches everything on. Extra capabilities bring noise, cost and, with connectors, unnecessary access to data. Each one in the answer should be doing a job.

### Self-check: Part A

1. Five Projects all need documents in the same house format. Where should the format rules live?
2. What is the difference between what a connector provides and what a Skill provides?
3. You need to know one public holiday date. Search or Research?

<details>
<summary><b>Brief answers</b></summary>

1. In a Skill, so there is one version that works across all of them.
2. A connector provides access to another tool. A Skill provides a method for doing a task.
3. Web search.

</details>

---

## Part B: Model and Effort Selection

### B1. Think in tiers

Model names change often. The tiers are more stable. As of January 2027:

| Tier | Character | Suits |
|---|---|---|
| **Haiku** | Fastest and cheapest | High-volume, simple work: classifying, extracting, short rewrites |
| **Sonnet** | Balance of speed and intelligence | Everyday professional work |
| **Opus** | Deeper capability, and Anthropic's suggested starting point for most workloads | Complex analysis, long documents, careful reasoning |
| **Fable** | Most capable and most expensive | The most demanding reasoning, where Opus at higher effort still falls short |

### B2. Effort is a separate choice

Effort sets how thorough Claude is on a given model. The levels run from Low through Medium, High and Extra high to Max, though not every model offers all of them.

- **Lower effort** for routine tasks and quick turnaround. It stretches your usage allowance.
- **Higher effort** for detailed document analysis, planning, maths and multi-step problems. It takes longer and uses your allowance faster.

You can change the model or the effort part-way through a chat. The change applies from the next response.

### B3. How to decide

1. **How complex is it?** Does it need several steps of reasoning, or is it pattern-following?
2. **What does an error cost?** Higher stakes justify more capability, as well as more review.
3. **How often, and how fast?** At high volume, speed and cost become the main concern.
4. **Is the cheaper option good enough?** Test it on a few real examples before paying for more.

Be ready to justify a choice against the alternatives: "Sonnet handled our ten sample tickets as well as Opus and responds faster, so we use it for triage and send contract queries to Opus."

> **Rule of thumb.** Start with the default. Move **up** when you see reasoning errors on good input. Move **down** when results are consistently fine and speed or volume matters.

### B4. What a bigger model will not fix

- Missing context in the prompt
- An outdated document in the Project
- A question that needs live data
- Exact arithmetic that should be run as code
- The need for human review

> **Likely trap.** Upgrading the model as an all-purpose fix. It is right only when the scenario shows a **reasoning** shortfall, with the inputs already in order.

### Self-check: Part B

1. A team labels 8,000 short comments a week as positive, neutral or negative. What would you try first?
2. What is the difference between choosing a model and choosing an effort level?
3. A Project gives outdated answers. Will a higher tier help?

<details>
<summary><b>Brief answers</b></summary>

1. A fast, low-cost tier such as Haiku, tested on a labelled sample before rollout.
2. The model sets the underlying capability. Effort sets how much work that model puts into the response.
3. No. It will reason better over the same outdated material.

</details>

---

## Part C: Context and Memory Management

### C1. Why long chats go wrong

The context window holds everything Claude is considering: your messages, files, its replies and tool results. In a long conversation, old drafts, rejected ideas and superseded figures compete with what you need now. Signs of trouble include forgotten instructions, earlier decisions resurfacing, and answers that grow vague.

### C2. Four responses

| Response | Use when |
|---|---|
| **Continue** | The thread is focused and the history is still useful |
| **Summarise, then restart** | The work continues, but the chat is cluttered. Ask for a summary of decisions, facts and open points, **check it**, and open a new chat with it |
| **Restart clean** | The topic has changed, or the chat is anchored on a bad premise |
| **Save to a Project** | Later chats or colleagues will need the result |

Check the summary before you rely on it. Summaries tend to lose exact figures, dates and exceptions.

### C3. How memory works

- Claude saves notes by topic as you chat. You can also ask it to remember something.
- You can **view, edit and delete** topics in settings, or tell Claude in chat what to change.
- **Each Project has its own memory.** A Project also uses your general account memory unless you turn that off for the Project. It does not use other Projects' memory.
- **Pausing** keeps what is saved, but stops Claude using it or adding to it. **Resetting** deletes all memory permanently, including Project memory.
- **Deleting a chat does not delete memories created from it.** Remove those separately.
- On Team and Enterprise plans, owners control whether memory is available.

Memory needs looking after. A changed job title, a finished project or an old preference will keep influencing answers until you correct it.

### C4. Incognito, and memory switched off

| | In your history? | Uses or adds to memory? |
|---|---|---|
| **Normal chat** | Yes | Yes, if memory is on |
| **Chat with memory switched off** | Yes | No |
| **Incognito chat** | No | No |

Use incognito when you do not want something to influence later chats, such as a one-off personal question or a neutral test of a prompt. Know its limits:

- It is **not zero retention**. Chats are kept for 30 days by default, and longer if an Enterprise organisation sets that.
- On Team and Enterprise plans, incognito chats are **included in the organisation's data exports**.
- It is not available inside Projects.
- The content is still sent to Claude. Incognito does not make a prohibited upload acceptable.

> **Likely trap.** Choosing incognito because the data is confidential. It affects history and memory. It does not change what you disclosed.

### Self-check: Part C

1. You delete a chat, but Claude still mentions a detail from it weeks later. Why?
2. A long chat is cluttered but the work is half finished. What should you do?
3. Can an Enterprise organisation see that an incognito chat took place?

<details>
<summary><b>Brief answers</b></summary>

1. The detail was saved to memory, which is not removed with the chat. Edit or delete the memory topic.
2. Ask for a summary of decisions, facts and open points, check it, and continue in a new chat.
3. Yes. Incognito chats are included in the organisation's data exports.

</details>

---

## Part D: Scenario Practice

These are original practice questions, not real exam items.

**1.** A policy team needs a cited overview of how eight countries regulate short-term rentals, including changes from the past few months. Which capability fits best?

- A. A standard chat, with an instruction to be thorough
- B. Research, followed by checking the key citations
- C. Memory, so that Claude builds up knowledge of the topic
- D. Code execution, to compare the countries precisely

**2.** A support team uses the most capable model at maximum effort to sort incoming emails into five categories. Accuracy is excellent, but replies are slow and the team hits its usage limits by noon. What should they try first?

- A. Keep the setup and ask the team to send fewer emails through it
- B. Stop using Claude for sorting
- C. Move all of their work, including complaint analysis, to the cheapest model
- D. Test a faster tier at lower effort on a sample, and switch the sorting task if accuracy holds

**3.** Dana manages two competing clients from one claude.ai account. She has noticed Claude mentioning one client's preferences while working on the other. What is the best way to organise the work?

- A. Use a separate Project for each client, review what is in account memory, and turn off account memory in those Projects if needed
- B. Add "do not mix up my clients" to each prompt
- C. Keep both clients in one Project so Claude can learn the difference
- D. Use incognito for everything, including long-running client work

**4.** A project manager's planning chat is 90 messages long. Claude has started using a launch date that was changed 40 messages ago. Planning will go on for weeks. What is the best approach?

- A. Increase the effort level so that Claude reads the chat more carefully
- B. Delete the chat and start again from nothing
- C. Save a checked summary of current decisions to a Project, and continue there in new chats
- D. Carry on and correct the date whenever it appears

<details>
<summary><b>Answers and reasoning</b></summary>

1. **B.** It is broad, current and multi-source, and the citations still need checking. C does not gather evidence. D computes, but there is nothing to compute.
2. **D.** Match the tier to the complexity, and test before switching. C applies the cheap option to work that may need more.
3. **A.** Projects separate the streams, and account memory is the layer that can carry details across. B relies on a reminder. D loses the continuity that long-running work needs.
4. **C.** It removes the superseded material and keeps what matters for later chats. A spends more effort on a cluttered history. B throws away the decisions.

</details>

---

**Next:** [Volume 5](05-workflow-design-and-integration.md) moves from single tasks to whole workflows: what to delegate, what to keep, and how to make it repeatable.
