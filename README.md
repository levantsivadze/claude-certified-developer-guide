[![Claude Certified Developer – Foundations (CCDV-F) — What the Exam Actually Asks You to Build](./book/claude-certified-developer-guide-social-800x400.jpg)](https://github.com/vkorost/claude-certified-developer-guide/releases/latest)

# Claude Certified Developer – Foundations (CCDV-F)

### What the Exam Actually Asks You to Build

A practitioner guide for the Anthropic **CCDV-F** certification: 23 chapters, around 85K words, covering all 25 skills across the eight exam domains. Request mechanics and failure seams, model and thinking settings, prompt placement, structured output, context and cost, tools and MCP servers, agents and Claude Code, application design, configuration, tracing, prompt injection, guardrails, secrets, and what happens after deploy.

The editorial position is this: nearly every wrong answer on this exam is a mechanism that works perfectly well somewhere else. A Skill where a server was needed, a context file where a hook was needed, a retry where the failure was permanent. So knowing that a mechanism exists is worth very little, and knowing what it is for is worth almost everything. The book argues each choice to the point where the boundary between two mechanisms is visible, on the theory that reasoning transfers to a scenario nobody has seen and a memorised feature list does not.

The other thing worth knowing before you start: **the exam changed on 7 December 2026.** It is now 70 items, 60 of them scored, and the domain weights are much flatter than before. Applications and Integration fell from 33.1% to 20%, while evaluation, testing and debugging rose from 2.6% to 10% and Claude Code from 3.1% to 8%. A reader who budgets study time by the old weights will spend their evenings in the wrong place. See [December 2026 exam update](#december-2026-exam-update) for what changed in the book.

> **This edition (November 2026).** A revised edition of [vkorost's original guide](https://github.com/vkorost/claude-certified-developer-guide), with two goals:
>
> - **Up to date.** Facts were re-checked against Anthropic's documentation in November 2026. Changes include API version `2026-10-21` (sampling parameters removed), Claude Opus 5.5, Sonnet 5.5 and Fable 5.2, new cache-read pricing and the 512-token cache minimum, task budgets, compaction, the stateless MCP spec (2026-07-28), the removal of forced `tool_choice` on current models, Workload Identity Federation and service accounts, data residency details, Claude Code's `auto` permission mode and `--bare` flag, and the updated API error behaviour. Endnotes that were re-checked say "accessed 2026-11-27"; the rest say "not re-checked for this edition".
> - **Easier to read.** Shorter sentences, plainer words, less bold, and worked examples added throughout. Structure, exam coverage and chapter order are unchanged; some chapter titles were simplified.
>
> The "Tested" note below refers to the original author's exam.

> **Tested.** I sat CCDV-F on 14 September 2026 and [passed](https://www.credly.com/earner/earned/badge/a7e99fb7-93cb-44c9-bc7e-176ce5e860cf). There were no other books, tutorials or courses.

## How the chapters are built

Every chapter carries the same apparatus in the same order, so you can open one you have not read and know where you are.

It opens with an italic summary naming the decision at stake and what it costs to get wrong. The headers underneath state their conclusions, which makes the header list inside a chapter a usable summary of it. Anything with parallel structure goes into a table instead of a paragraph. Mistakes get names, in bold. A mistake with a name is one you can recognise among options you are seeing for the first time.

Each chapter then takes apart the way wrong answers are constructed from its own material, and closes that section on a three-column table pairing a signal in the question with the answer it normally points to and the trap it normally conceals. The rows are cues, not worked cases, which is what lets them apply to a scenario set in some industry the book never once mentions.

Then a closing list of things to remember, written so each line survives with the chapter shut.

If you are short of time, that closing list is the part to know about. Read all twenty-three of them first, then go back into the chapters behind any line you could not immediately justify.

## Contents

Every chapter below links to its Markdown source. The PDF and EPUB carry the same text.

[**Preface**](./book/chapters/00-preface.md)

**Part I. What this exam is asking**

1. [What This Exam Tests That an Interview Doesn't](./book/chapters/01-what-the-exam-is-actually-testing.md)

**Part II. The call, and the model behind it**

2. [Four Parts to Every Call, and Three Places It Breaks](./book/chapters/02-how-a-request-reaches-claude.md)
3. [Messages, Streaming, Batches: Who Is Waiting Decides](./book/chapters/03-the-api-surface-you-will-be-asked-about.md)
4. [Choosing a Model Starts With Three Numbers](./book/chapters/04-choosing-a-model.md)

**Part III. Getting an answer you can use**

5. [Where You Put an Instruction Is a Trust Decision](./book/chapters/05-prompts-that-hold-their-shape.md)
6. [Valid Format Doesn't Mean Correct](./book/chapters/06-output-a-program-can-consume.md)
7. [The Context Window Is a Budget, and Everything Competes for It](./book/chapters/07-context-as-a-budget.md)
8. [Cost Comes From What You Resend, Not What You Ask](./book/chapters/08-cost-and-tokens.md)

**Part IV. Giving Claude something to do**

9. [The Tool Description Is Input, Not Documentation](./book/chapters/09-tools-claude-selects-correctly.md)
10. [One Server, Many Clients, Transport Chosen by Location](./book/chapters/10-mcp-servers.md)
11. [Four Mechanisms, Chosen by What Has to Run](./book/chapters/11-built-in-custom-skill-or-mcp.md)

**Part V. Agents, and what you stop owning**

12. [Known Steps Need a Chain; Unknown Steps Need an Agent](./book/chapters/12-workflow-or-agent.md)
13. [The Loop, the Harness, and What You Stop Owning](./book/chapters/13-building-the-agent.md)
14. [Permission Modes, and Where the Human Check Goes](./book/chapters/14-claude-code-as-a-configured-tool.md)

**Part VI. The application around the model**

15. [The Constraints Nobody Mentions Decide the Design](./book/chapters/15-requirements-before-architecture.md)
16. [Boundaries, Sessions, and Where Instructions Land](./book/chapters/16-designing-the-application.md)
17. [REST, Versioning, Review: the Exam Beyond Claude](./book/chapters/17-the-engineering-around-the-model.md)
18. [An Unpinned Version Is an Untracked Change](./book/chapters/18-configuration-as-a-tracked-artifact.md)

**Part VII. Things that go wrong**

19. [A Test Says It Broke; a Trace Says Where](./book/chapters/19-evals-testing-and-tracing.md)
20. [The Attack Arrives as Content You Asked For](./book/chapters/20-untrusted-input.md)
21. [A Rule in a Prompt Is Not Enforcement](./book/chapters/21-guardrails-that-hold.md)
22. [One Credential: What It Reaches, and for How Long](./book/chapters/22-secrets-and-identity.md)

**Part VIII. After go-live**

23. [Deploy Is a Phase Boundary, Not the End](./book/chapters/23-shipping-and-what-comes-after.md)

**Back matter**: [Coverage Map](./book/chapters/95-coverage-map.md) · [Glossary](./book/chapters/96-glossary.md)

## Why the chapters are not in exam order

The published blueprint lists eight domains in a fixed order, and this book does not follow it.

Blueprint order is a filing system. It groups skills by the department that owns them, which is the correct way to write an exam and the wrong way to learn anything, because it separates decisions that get made in the same hour and joins decisions that are months apart. Choosing a request shape and knowing who is waiting for it are one act, and the blueprint files them under different skills. So the chapters run in the order the work happens: what a call is, then what the model does with it, then what you feed it, then what you let it call, then whether it needs a loop at all, then the application around it, then everything that goes wrong, then go-live.

An ordering bet like that is only defensible if it costs no coverage, so the book carries a proof of it. The [Coverage Map](./book/chapters/95-coverage-map.md) maps **every skill to exactly one owning chapter**, with the chapters that support it alongside. The original map was generated from the blueprint and failed to build if any skill was unclaimed or claimed twice; the December 2026 revision was rebuilt by hand to the same rule.

## The eight domains

Weights are for the exam from 7 December 2026, which publishes them per domain. The earlier weight follows in brackets. Read the chapter numbers as where this book spends its pages.

- **Applications and Integration** (20%, was 33.1%; Chs [2](./book/chapters/02-how-a-request-reaches-claude.md), [3](./book/chapters/03-the-api-surface-you-will-be-asked-about.md), [16](./book/chapters/16-designing-the-application.md), [18](./book/chapters/18-configuration-as-a-tracked-artifact.md), with [15](./book/chapters/15-requirements-before-architecture.md), [17](./book/chapters/17-the-engineering-around-the-model.md) and [23](./book/chapters/23-shipping-and-what-comes-after.md) in support): still the largest domain, now about the Messages API, application boundaries, configuration and resilience rather than general software engineering. Who is waiting decides the request shape. A boundary exists whether or not anybody drew it. Errors sort by whether the clock could change them, and a prompt edited in production is a deployment.
- **Agents and Workflows** (17%, was 14.7%; Chs [12](./book/chapters/12-workflow-or-agent.md), [13](./book/chapters/13-building-the-agent.md)): the test that settles workflow against agent before any comparison starts, runtime choice between a custom loop, the Agent SDK and Managed Agents, hooks that fail closed, setting sources, and what a coordinator owns at every handoff.
- **Prompt and Context Engineering** (15%, was 11.0%; Chs [5](./book/chapters/05-prompts-that-hold-their-shape.md), [6](./book/chapters/06-output-a-program-can-consume.md), [7](./book/chapters/07-context-as-a-budget.md)): sorting a prompt by who could have written it, structured output and defensive parsing, grounding with citations and a permitted "not found", and clearing, compacting or starting fresh in a long session.
- **Model Selection and Optimization** (12%, was 16.8%; Chs [1](./book/chapters/01-what-the-exam-is-actually-testing.md), [4](./book/chapters/04-choosing-a-model.md), [8](./book/chapters/08-cost-and-tokens.md)): why one request run twice returns two answers and why the sampling dial is gone, model and thinking and effort as three settings rather than one quality dial, release planning, and cost as a function of what you resend.
- **Eval, Testing, and Debugging** (10%, was 2.6%; Ch [19](./book/chapters/19-evals-testing-and-tracing.md)): the domain that grew most. Choosing a grader, a case set and a number that make a release decision defensible, calibrating a judge on cases it was not tuned on, and locating a failure in the integration layer or in the model's output.
- **Tools and MCP** (10%, was 10.6%; Chs [9](./book/chapters/09-tools-claude-selects-correctly.md), [10](./book/chapters/10-mcp-servers.md), [11](./book/chapters/11-built-in-custom-skill-or-mcp.md)): a tool description read as an input rather than as documentation, transport following process locality, and the one question that removes two of four candidate mechanisms before you compare anything.
- **Claude Code** (8%, was 3.1%; Ch [14](./book/chapters/14-claude-code-as-a-configured-tool.md)): authority handed over once in a file and inherited by every session afterwards, skills only a person may start, plugins that are enabled but not installed, and resuming the right headless session.
- **Security and Safety** (8%, was 8.1%; Chs [20](./book/chapters/20-untrusted-input.md), [21](./book/chapters/21-guardrails-that-hold.md), [22](./book/chapters/22-secrets-and-identity.md)): injected instructions weighed alongside yours, defences ranked by how far outside the writable channel they sit, and a credential treated as a population of copies with a reach and a lifespan each.

Each chapter names the mistakes that wrong answers are built out of, in bold, because a mistake you can name is one you can recognise in an option list you have never seen.

## How it was made

The corpus is Anthropic's own documentation, downloaded in August 2026: close to 500 pages across the platform, Claude Code and the protocol specification. Plus the published exam guide, and a handful of Anthropic engineering and research posts for the few topics the product documentation does not cover.

Those three sit in a strict order, and the order does real work. The documentation and the exam guide may ground a claim outright, and where the two ever differ the documentation wins. The engineering posts are consulted only where both are silent, which is why so few of them are cited.

The posts, all seven of them, since "a handful" is vaguer than it needs to be:

- [**Building Effective AI Agents**](https://www.anthropic.com/engineering/building-effective-agents) — the workflow-versus-agent boundary and the five named workflow shapes.
- [**Effective context engineering for AI agents**](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — the discipline the documentation demonstrates everywhere and names nowhere.
- [**Writing effective tools for AI agents**](https://www.anthropic.com/engineering/writing-tools-for-agents) — why a tool description is read at selection time and not as documentation.
- [**Equipping agents for the real world with Agent Skills**](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) — what a Skill packages, and what it cannot.
- [**How we built our multi-agent research system**](https://www.anthropic.com/engineering/multi-agent-research-system) — coordinator budgets, handoffs, and the token cost of parallel exploration.
- [**Patterns and problems in multiagent systems**](https://www.anthropic.com/research/multiagent-systems) — what goes wrong once several agents disagree.
- [**Demystifying evals for AI agents**](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — what a single check can and cannot observe.

Each is cited by name and URL in the endnote of the chapter that uses it, so you can go and read the source rather than take the book's word for it.

Two of my own tools did the gathering.

- [**site2vault**](https://github.com/vkorost/site2vault) mirrored Anthropic's documentation sites into local Obsidian vaults, so the writing read from files instead of paying for web fetches. It also fixes the corpus in place, so the book was written against one specific snapshot and not against whatever the docs happened to say later.
- [**YTubeFetch**](https://github.com/vkorost/ytubefetch) pulled the subtitles from a few dozen YouTube recordings of people describing this exam to each other.

Those YouTube recordings ground no sentence in the book. They were read as a list of topics worth having on the table and never as evidence of anything. What a crowd repeats about an exam is a rumour that has been through a lot of mouths, and the useful response to a rumour is to go and look, not to print it. Where the recordings pointed at something, the book went to the documentation and found out.

The book itself was assembled with Claude Code using techniques described in [weekend-diy-book](https://github.com/vkorost/weekend-diy-book): per-chapter assembly under explicit constraints, an anti-repetition registry, automated gates on every chapter, multi-pass review, editorial revision, and final DOCX generation. Every claim about how something behaves traces to a documentation page, and the endnote carries that page's own URL, so you are never handed a title you then have to go and search for.

## Download

- [**PDF**](https://github.com/vkorost/claude-certified-developer-guide/releases/latest/download/Claude-Certified-Developer-Foundations.pdf) - for offline reading and print.
- [**EPUB**](https://github.com/vkorost/claude-certified-developer-guide/releases/latest/download/Claude-Certified-Developer-Foundations.epub) - for e-readers.

Both are attached to the original author's [latest release](https://github.com/vkorost/claude-certified-developer-guide/releases/latest), which is the **original edition**.

To build an EPUB of **this edition** yourself (requires [pandoc](https://pandoc.org/)):

```bash
pandoc book/chapters/*.md -o Claude-Certified-Developer-Foundations.epub \
  --toc --toc-depth=1 --split-level=1 \
  --epub-cover-image=book/Claude-Certified-Developer-Foundations-Cover.jpg \
  --metadata title="Claude Certified Developer – Foundations (CCDV-F)" \
  --metadata subtitle="What the Exam Actually Asks You to Build — Updated Edition, November 2026" \
  --metadata lang=en-GB
```

## What's in this repo

- `README.md`: this file.
- `book/chapters/`: every chapter as an individual Markdown file, plus the preface, the coverage map, and the glossary. Endnotes sit at the end of each chapter that has them, with the source URL in the note.
- `book/Claude-Certified-Developer-Foundations-Cover.jpg`: the cover.
- `book/claude-certified-developer-guide-social-800x400.jpg`: the social preview card.
- [`LICENSE`](./LICENSE): CC BY-NC-SA 4.0.

The PDF and EPUB are attached to the release instead of committed. Both are already-compressed archives that git cannot delta, so committing them would store a near-complete copy per revision and grow the repository permanently.

The documentation vaults, the pipeline, and the working files are not published. Neither is any exam-question material: the credential's exam guide places exam content under NDA, and nothing of that kind appears in this book, in this repository, or in any file linked from it.

## December 2026 exam update

The exam changed on 7 December 2026, and the book was revised for it on 8 December 2026.

**What changed in the exam.** It now has 70 items (60 scored, 10 unscored), written as scenarios, with new domain weights and 24 skills in place of 25. These figures come from third-party summaries of the updated exam guide, [Preporato's open study guide](https://github.com/preporato/claude-certification-guide/blob/main/ccdv-f/guide.md) and Matthew Purcell's December 2026 practice set, which agree with each other. They are not the official guide, so confirm them against Anthropic's published exam guide.

**What changed in the book.**

- The preface, this README and the [Coverage Map](./book/chapters/95-coverage-map.md) carry the new format, weights and skills, with the old weights kept for comparison.
- Every chapter opens with a note naming the December skills it owns or supports.
- New material, each claim cited to current documentation:
  - **Ch 19:** designing an evaluation (grader choice, judge calibration on held-out labels, pass@k against pass^k, per-class reporting), plus empty retrieval and missing tool definitions as integration failures.
  - **Ch 6:** grounding and citations, including the rule that citations and structured outputs cannot share a request.
  - **Ch 14:** skills only a person may start, plugins enabled but not installed on CI runners and cloud sessions, and `--resume` with a session ID.
  - **Ch 13:** hook callbacks that fail open, and `setting_sources` replacing its default.
  - **Ch 7:** when to start a fresh session instead of compacting.
  - **Ch 3:** image downscaling and cropping.
  - **Chs 1 and 4:** API version `2026-10-21` removing `temperature`, `top_p` and `top_k`.
  - **Ch 3:** streaming tool input (`input_json_delta`) and which content block each file type takes.
  - **Ch 10:** remote MCP servers over HTTP with OAuth for per-caller identity.
  - **Ch 12:** subagent selection by description, and resuming a subagent by its agent ID.
  - **Ch 21:** the Agent SDK's permission evaluation order, and why `canUseTool` never runs in bypass mode.
  - **Ch 22:** keeping API keys out of client apps: a back end per environment, or App Attest on Apple platforms.
- **70 worked examples** (see below).
- Chapters 15, 17 and 23 now support skills rather than owning them.

**Worked examples.** Every one of the 70 scenarios in Matthew Purcell's practice set is adapted into the chapter that owns its subject, as a section called *Worked Examples From the December 2026 Practice Set* placed before *What to Remember*. Each gives the scenario, the options, the answer and why, and why the other options fail, reasoned from that chapter. The book's guidance was checked against every answer in the set, and the gaps the set exposed were filled with cited material, so the chapters and the examples agree. The examples are practice items written by a third party, not exam questions.

| Chapter | Practice set items |
|---|---|
| 1 | 5.1, 5.3 |
| 2 | 2.12, 2.13 |
| 3 | 2.1, 2.2, 2.3, 2.4, 2.5, 2.7, 2.14 |
| 4 | 5.4, 5.5 |
| 5 | 6.4, 6.5, 6.6 |
| 6 | 2.8, 6.1, 6.7, 6.8, 6.9 |
| 7 | 1.10, 1.12, 6.2, 6.3, 6.10 |
| 8 | 5.2, 5.6, 5.7, 5.8 |
| 9 | 8.1, 8.2, 8.7 |
| 10 | 8.4, 8.5 |
| 11 | 3.6, 8.3, 8.6 |
| 12 | 1.1, 1.2, 1.4, 1.8, 1.11 |
| 13 | 1.3, 1.5, 1.6, 1.7, 1.9 |
| 14 | 2.9, 2.10, 3.1, 3.2, 3.3, 3.4, 3.5 |
| 16 | 2.6 |
| 18 | 2.11 |
| 19 | 4.1 to 4.7 |
| 20 | 7.1, 7.2, 7.5 |
| 21 | 7.3, 7.4 |
| 22 | 7.6 |

## Coverage cutoff

The original edition consulted documentation through September 2026. This edition re-checked the time-sensitive facts against the documentation in November 2026. The Claude platform, Claude Code and MCP are under active development, and the model lineup in particular moves faster than any book about it. The text documents behaviour as of its writing date. Verify time-sensitive claims against current documentation before relying on them for a production decision or for the exam.

## AI assistance, scope of

The book was written by Claude Code under my instruction, and the preface says so to the reader in its first sentence instead of burying it down here. The pipeline ran one writer agent per chapter, sequentially, each drafting, self-repairing, and running its own instruments, with the orchestrator re-running every check independently instead of trusting the self-report. Editorial decisions about structure, ordering, framing, and which positions to take were mine. Fact-checking was bounded by the source corpus, and the automated gates are what held that boundary.

## What's not in scope

This is not a Claude Code tutorial, a getting-started guide, a prompt cookbook, or an API reference. Apart from the 70 worked examples adapted from Purcell's practice set, it contains no drills; it is not a question bank. The reader is assumed to be a working developer who has called an API and knows what a tool call, a context window and a retry are. The book does not teach you to use the platform; it teaches you to choose correctly between mechanisms that all work, which is what the exam is asking.

If you are after the architecture credentials instead, [claude-certified-architect-professional-guide](https://github.com/vkorost/claude-certified-architect-professional-guide) is the same treatment for CCAR-P, and [claude-certified-architect-guide](https://github.com/vkorost/claude-certified-architect-guide) for CCAR-F.

## Disclaimer

This repository is an independent, unofficial study guide. It is not produced, endorsed, sponsored, or reviewed by Anthropic. "Claude", "Claude Code" and "Claude Certified Developer" are trademarks of Anthropic, PBC, used here for descriptive reference only.

## Author

I am not employed by Anthropic or any AI vendor. The book was produced independently and represents no company's views. The analytical framework, the named concepts, and the structural argument are original to this work. The facts are drawn from the cited public corpus.

## License

Everything here (the chapter `.md` files, this README, and the cover) is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. See [`LICENSE`](./LICENSE).

**Third-party material.** The worked-example scenarios are adapted from Matthew Purcell, *Claude Certified Developer – Foundations: Full Practice Question Set, December 2026 Updated Exam* (7 December 2026), licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). They have been shortened and reworded, and the explanations rewritten to refer to this book. Purcell's licence requires attribution and non-commercial use, both of which this repository's licence also requires; keep his credit when you reuse those sections.

You may share and adapt it for non-commercial purposes with attribution. Commercial reuse or redistribution of the written content, including republication as a book, a course, or any paid resource, is not permitted, and any derivative must carry the same license.

---

[![Claude Certified Developer Foundations cover](./book/Claude-Certified-Developer-Foundations-Cover.jpg)](https://github.com/vkorost/claude-certified-developer-guide/releases/latest/download/Claude-Certified-Developer-Foundations.pdf)
