# Volume 6: Configuration and Knowledge Management

**Domain 5 of 6 · 15% of the exam**
Mental model in play: **B6** (fix the layer that is broken).

---

## What is in this volume

| Part | Official objective |
|---|---|
| **A** | Project Configuration |
| **B** | Connector and Knowledge Management |
| **C** | Persistent-Instruction Design |
| **D** | Configuration Lifecycle and Degradation |
| **E** | Scenario practice |

Two skills matter most here: putting each requirement in the right layer, and finding the faulty layer when quality drops. Product details were checked against Anthropic's help centre on 1 January 2027.

---

## Part A: Project Configuration

### A1. The layers

| Layer | Holds | Example |
|---|---|---|
| **Project instructions** | How Claude should behave in every chat | "Write for non-specialist readers. Cite the policy section." |
| **Project knowledge** | What Claude should refer to | The current policy handbook |
| **Skill** | How to carry out a specific procedure | The steps and template for a board paper |
| **Project memory** | Notes that build up as you work | "The team prefers tables to long prose" |
| **The prompt** | What is needed this time | "Summarise section 4 for new starters" |

### A2. Choosing the layer

Ask these in order:

1. **Is it only for this request?** Put it in the prompt.
2. **Is it a rule for every chat in this Project?** Put it in the instructions.
3. **Is it reference material?** Put it in knowledge.
4. **Is it a procedure or format, possibly needed elsewhere too?** Make it a Skill.
5. **Is it a preference that applies to everything you do?** Use your account-wide instructions.

> **Likely trap.** Pasting a 30-page policy into the instructions, or putting a behavioural rule in an uploaded file and hoping it will be followed. Rules go in instructions. Reference goes in knowledge.

### A3. Keep unrelated work apart

Use one Project for each client, product or stream. Files in one Project are not used in others, and each Project has its own memory. Mixing streams in one Project invites the wrong file, tone or client detail into an answer.

Account memory can also reach into a Project. Turn off account memory for a Project that must be isolated.

### A4. Sharing

On Team and Enterprise plans, classic Projects can be shared. **Can view** lets members use the Project and see its contents. **Can edit** lets them change the instructions and knowledge as well. Your chats stay private unless you share them.

Give edit access to the few people who maintain the Project, and view access to everyone else. Remember that anyone with access can see the knowledge files, so check what is in them before sharing.

> **A newer version of Projects is in beta.** It runs work in parallel threads from one conversation, and for now these Projects are private to their creator. The layers above still apply, but check which version you have before planning around sharing.

### Self-check: Part A

1. Where does each belong: (a) "always use British spelling", (b) the 2027 price list, (c) the steps for producing a monthly variance report?
2. Who should have edit access to a shared Project?

<details>
<summary><b>Brief answers</b></summary>

1. (a) Project instructions, or account-wide instructions if it applies to everything you do. (b) Project knowledge. (c) A Skill.
2. Only those responsible for maintaining it. Everyone else needs view access.

</details>

---

## Part B: Connectors and Knowledge Management

### B1. Upload or connect?

| | Upload a file | Connect a source |
|---|---|---|
| **Good for** | Stable, approved reference material | Information that changes or lives in another system |
| **Strength** | You control exactly what Claude sees | Nobody has to keep re-uploading |
| **Weakness** | Goes stale until someone replaces it | Can bring in noise, drafts or too much access |
| **Example** | A signed contract, a brand guide | A live tracker, a shared inbox |

> **Rule of thumb.** Ask how often it changes, and who needs to control the version. A fixed, authoritative document suits an upload. A moving source suits a connection.

### B2. What to know about connectors

- **They inherit your permissions.** Claude cannot see what you cannot see. That also means it can reach *everything you can*, including old drafts and confidential folders.
- **Some can act as well as read.** The Gmail connector can draft and send. Keep approval on for actions that matter.
- **On Team and Enterprise plans, an owner must enable a connector first.** Each person then signs in with their own account, unless an administrator has set up automatic connection.
- **Owners can restrict actions,** for example by allowing reading and blocking writing.
- **Not everything comes through.** Files from Google Drive are read as text, so images inside a document are not processed.
- **"Live" has limits.** A Google Doc added to a Project syncs, but changes in a large Project can take a few hours to show. A Google Doc added to an ordinary chat is a copy, and does not update.
- **Custom connectors are not verified by Anthropic.** Connect only to servers you trust.

### B3. Curate the knowledge

More files do not mean better answers. Claude has to work out which are relevant and which to believe.

- Keep **one current version** of each document. Remove the superseded ones.
- Use clear names with dates or versions: `travel-policy-2027-01.pdf`, not `final_v3_NEW.pdf`.
- Remove duplicates, drafts and files unrelated to the Project's purpose.
- Point connectors at a specific folder or type of item where you can.
- Give someone ownership of the files and a date to review them.

On paid plans, a Project whose knowledge approaches the context limit switches automatically to retrieval. Claude then searches for the relevant passages and does not load everything. This allows far more material, but it makes clear names and clean content matter even more.

### Self-check: Part B

1. A team re-uploads the same tracker every morning. What would you suggest?
2. Two versions of the leave policy are in the Project. What is the risk?
3. Does connecting Google Drive give Claude access to your manager's private files?

<details>
<summary><b>Brief answers</b></summary>

1. Connect the source, subject to policy, so that Claude can read the current version.
2. Claude may use the old one, or blend the two. Keep only the current version.
3. No. It inherits your permissions, so it can see only what you can.

</details>

---

## Part C: Persistent-Instruction Design

### C1. What belongs in standing instructions

**Include** what is true every time: audience, tone, terminology, required structure, sources to use, what to do when information is missing, and what to avoid.

**Leave out** one-off details, long reference documents, and anything that changes weekly.

### C2. Write them to be followed

| Weak | Strong |
|---|---|
| "Be professional." | "Use plain English, short paragraphs and no exclamation marks. Address the reader as 'you'." |
| "Don't make mistakes." | "Use only the attached handbook. If it does not cover the question, say so and suggest contacting HR." |
| "Keep it short unless more is needed." | "Answer in under 150 words. If the question covers several policies, use one short section for each." |

Good standing instructions are:

- **Specific** enough that two people would read them the same way
- **Consistent**, with no rules that conflict
- **Prioritised**, saying which rule wins when two meet
- **Explained** where the reason helps with cases you did not foresee
- **Short** enough that the important points stand out

An example of good output often does more than another paragraph of rules.

### C3. Test them

Try several kinds of request: a typical one, an awkward one, and one that falls outside the scope. Look for variation between runs, then tighten the rule that caused it.

Inconsistency usually has one of three causes: vague wording, rules that conflict, or requests so varied that they need separate Projects.

> **Likely trap.** Users keep typing the same correction into every prompt. The fix is to move it into the standing instructions, not to remind the users.

### Self-check: Part C

1. Instructions say "be concise" and also "explain every step in full". What will happen?
2. What kind of information should stay out of standing instructions?

<details>
<summary><b>Brief answers</b></summary>

1. Results will vary, because Claude has to guess which rule wins. Say when each applies.
2. One-off details, long reference material and anything that changes often.

</details>

---

## Part D: Configuration Lifecycle and Degradation

### D1. Projects decay

A Project that works in January can disappoint in June with nobody having touched it. Policies change, files age, memory accumulates and Skills get updated. Plan for maintenance from the start.

### D2. Diagnose by symptom

| Symptom | Layer to check first | Typical fix |
|---|---|---|
| Correct style, outdated facts | Knowledge | Replace the stale file, remove the old one |
| Details from another client or project | Memory, or mixed content | Delete the stray memories, separate the work, isolate the Project |
| Tone or structure has changed in every chat | Instructions | Look for recent edits and conflicts |
| One type of document now looks different | Skill | Check whether the Skill was updated |
| Good at first, worse late in a long chat | Conversation context | Summarise and restart |
| Facts and format are right, reasoning is shallow | Model or effort | Check the settings, then raise the tier or the effort |
| Live information is missing | Connector | Check the sign-in, permissions and sync |

### D3. A method

1. **Describe the symptom precisely.** What is wrong, since when, for whom?
2. **Ask what changed.** Files, instructions, Skills, memory, people or model?
3. **Isolate the layer.** Ask Claude which document it used. Try the same prompt in a new chat, or with memory switched off for that chat.
4. **Fix that layer only.**
5. **Retest** with the prompt that failed, plus one that was working.
6. **Prevent a repeat** by assigning an owner and a review date.

Two symptoms can have two causes. If a Project quotes old prices **and** mentions another client, both the knowledge and the memory need attention. An answer that fixes only one is incomplete.

> **Likely trap.** Rebuilding the whole Project or upgrading the model when the scenario clearly points to one file. Match the fix to the evidence.

### D4. A light maintenance routine

| When | Check |
|---|---|
| Whenever a source document changes | Replace it, and remove the old version |
| Monthly | Review memory, and run two or three standard test prompts |
| Quarterly | Review the instructions, Skills, connectors and who has access |
| When the owner changes | Hand over ownership and confirm access |

The intervals are suggestions. Set them by how quickly your material changes.

### Self-check: Part D

1. Board papers suddenly have a different layout, while all other outputs are unchanged. Where do you look first?
2. How can you tell a memory problem from a knowledge problem?

<details>
<summary><b>Brief answers</b></summary>

1. The board-paper Skill, since only that document type is affected.
2. Ask which source was used, and try the prompt with memory switched off. If the stray detail disappears, memory was the cause. If it stays, check the files and instructions.

</details>

---

## Part E: Scenario Practice

These are original practice questions, not real exam items.

**1.** An HR Project answers staff questions from an uploaded handbook. Since the new parental leave policy came out last month, answers have been well written but quote the old entitlement. What should be done first?

- A. Rewrite the Project instructions to stress accuracy
- B. Replace the handbook with the current version and remove the old one
- C. Move the Project to a more capable model
- D. Reset all memory

**2.** A marketing team's Project has 140 files, including drafts, old campaigns and three brand guides. Answers vary depending on which file Claude finds. What is the best fix?

- A. Add the most important files a second time so that they stand out
- B. Ask users to name the right file in every prompt
- C. Connect the whole shared drive so that Claude has the full picture
- D. Keep one current brand guide, remove the drafts and old material, and name files clearly

**3.** Every member of a team adds "use our report template, and put risks before costs" to each prompt. Some forget, so reports differ. The same template is used in four other Projects. What is the best solution?

- A. Create a Skill with the template and ordering rules, and make it available to the team
- B. Email the team a reminder of the wording
- C. Put the template into one person's memory
- D. Ask for a longer report so that nothing is left out

**4.** A consultant needs Claude to work from a client's project tracker, which is updated several times a day. They also have a signed statement of work. How should these be supplied?

- A. Upload both once, at the start of the project
- B. Connect the folders for both, including all of the client's archived material
- C. Connect the tracker if policy allows, and upload the signed statement of work
- D. Paste the tracker into the Project instructions each morning

**5.** An account manager's Project for Client A has begun quoting last year's service levels, and has twice mentioned a discount agreed with Client B. Instructions and Skills have not changed. What is the best response?

- A. Replace the outdated service document only
- B. Replace the outdated service document, remove the Client B details from memory, and keep the two clients' work separate
- C. Rewrite the instructions and raise the effort level
- D. Delete the Project and go back to ordinary chats

<details>
<summary><b>Answers and reasoning</b></summary>

1. **B.** Good style with outdated facts points to knowledge. The other options change layers that are working.
2. **D.** The problem is uncurated knowledge. A and C add noise. B pushes the burden onto the users.
3. **A.** It is a procedure shared across Projects, so a Skill fits. B still depends on people remembering. C is personal and not shared.
4. **C.** The changing source is connected, and the fixed document is uploaded. A goes stale within hours. B brings in noise and unnecessary access.
5. **B.** There are two symptoms with two causes. A fixes half. C changes layers the scenario says have not changed. D overcorrects.

</details>

---

**Next:** [Volume 7](07-responsible-use-data-protection-and-governance.md) covers the last domain: whether a use is appropriate, how to protect data, and how to deal with policy gaps.
