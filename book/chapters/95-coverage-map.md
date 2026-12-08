# Coverage Map

**Summary:** *Every skill on the blueprint in force from 7 December 2026, the weight of its
domain, and the chapter that owns it. Use this to find the chapter behind a weakness rather
than reading in order. The December guide publishes weights per domain, not per skill, so
the domain weight is the finest number available and the one your study time should follow.*

## Where These Numbers Come From

The exam changed on **7 December 2026**. The book was written against the earlier guide, and
this map was rebuilt by hand for the new one. The figures below, **70 items** of which **60
are scored**, eight domains, and **24 skills**, come from third-party summaries of the
updated exam guide: Preporato's open study guide, which states that its facts were checked
against the official guide (version 1.1, effective 7 December 2026), and Matthew Purcell's
December 2026 practice set, which gives the same domain weights.<sup>[1]</sup> They agree
with each other. They are not the official guide, so **check the domain weights against
Anthropic's published exam guide** before you plan your study time around them. The skill
numbers (1.1, 1.2 and so on) follow the order in which those sources list each domain's
skills and may not match the numbering in the official guide.

## Domain 1: Agents and Workflows (17%)

| Skill | Owned by | Also supports |
|---|---|---|
| **1.1** Architecture and Runtime Selection | Chapter 12, *Known Steps Take a Chain; Unknown Ones an Agent* | Chapter 13 |
| **1.2** Agent SDK Construction and Hooks | Chapter 13, *The Loop, the Harness, and What You Stop Owning* | |
| **1.3** Agent Pattern Diagnosis | Chapter 12, *Known Steps Take a Chain; Unknown Ones an Agent* | Chapter 13 |

## Domain 2: Applications and Integration (20%)

| Skill | Owned by | Also supports |
|---|---|---|
| **2.1** Messages API Mechanics | Chapter 3, *Messages, Streaming, Batches: Who Is Waiting Decides* | Chapter 2 |
| **2.2** Application Boundary and Surface Behavior | Chapter 16, *Boundaries, Sessions, and Where Instructions Land* | Chapter 15 |
| **2.3** Configuration and SDLC Integration | Chapter 18, *An Unpinned Version Is an Untracked Change* | Chapters 4, 17, 23 |
| **2.4** Integration Resilience | Chapter 2, *Four Parts to Every Call, and Three Places It Breaks* | Chapters 17, 19 |

## Domain 3: Claude Code (8%)

| Skill | Owned by | Also supports |
|---|---|---|
| **3.1** Claude Code Operation | Chapter 14, *Permission Modes and Where the Human Gate Goes* | |
| **3.2** Claude Code Customization and Extension | Chapter 14, *Permission Modes and Where the Human Gate Goes* | Chapters 11, 21 |

## Domain 4: Eval, Testing, and Debugging (10%)

| Skill | Owned by | Also supports |
|---|---|---|
| **4.1** Evaluation Design | Chapter 19, *A Test Says It Broke; a Trace Says Where* | |
| **4.2** Failure-Mode Diagnosis | Chapter 19, *A Test Says It Broke; a Trace Says Where* | |

## Domain 5: Model Selection and Optimization (12%)

| Skill | Owned by | Also supports |
|---|---|---|
| **5.1** Generation Mechanics and Model Options | Chapter 1, *What This Exam Tests That an Interview Does Not* | |
| **5.2** Model Tier Selection and Release Planning | Chapter 4, *A Model Choice Is Three Numbers You Were Not Given* | Chapters 15, 18, 23 |
| **5.3** Cost Diagnosis and Optimization | Chapter 8, *Cost Follows What You Resend, Not What You Ask* | |

## Domain 6: Prompt and Context Engineering (15%)

| Skill | Owned by | Also supports |
|---|---|---|
| **6.1** Context Management for Long-Running Sessions | Chapter 7, *The Window Is a Budget, and Everything Competes* | |
| **6.2** Prompt Revision | Chapter 5, *Instruction Placement Is a Trust Decision* | |
| **6.3** Structured Output and Defensive Parsing | Chapter 6, *Schema-Valid Is Not the Same as Correct* | |
| **6.4** Grounding and Source Citation | Chapter 6, *Schema-Valid Is Not the Same as Correct* | |

## Domain 7: Security and Safety (8%)

| Skill | Owned by | Also supports |
|---|---|---|
| **7.1** Prompt Injection and Jailbreak Defense | Chapter 20, *The Attack Arrives as Content You Asked For* | |
| **7.2** Deterministic Guardrails and Least Privilege | Chapter 21, *A Rule in a Prompt Is Not Enforcement* | |
| **7.3** API Key and Credential Handling | Chapter 22, *One Credential: What It Reaches, and for How Long* | |

## Domain 8: Tools and MCP (10%)

| Skill | Owned by | Also supports |
|---|---|---|
| **8.1** Tool Design and Response Shaping | Chapter 9, *The Description Is the Input, Not the Documentation* | |
| **8.2** MCP Server Development and Integration | Chapter 10, *One Server, Many Clients, Transport by Locality* | |
| **8.3** Capability Mechanism Selection | Chapter 11, *Four Mechanisms, Decided by What Must Execute* | |

## Where the Weight Is, and Where It Moved

Reading order follows the order you meet the decisions, not the blueprint, so a domain is
spread across the book rather than gathered into one place. The December blueprint is far
flatter than the one it replaced. No domain is above 20%, and the old thirteen-fold spread
between the largest and smallest domain is now two and a half to one.

| Domain | Until 6 Dec 2026 | From 7 Dec 2026 | Chapters covering it |
|---|---|---|---|
| 1 Agents and Workflows | 14.7% | **17%** | 12, 13 |
| 2 Applications and Integration | 33.1% | **20%** | 2, 3, 15, 16, 17, 18, 23 |
| 3 Claude Code | 3.1% | **8%** | 14 |
| 4 Eval, Testing, and Debugging | 2.6% | **10%** | 19 |
| 5 Model Selection and Optimization | 16.8% | **12%** | 1, 4, 8 |
| 6 Prompt and Context Engineering | 11.0% | **15%** | 5, 6, 7 |
| 7 Security and Safety | 8.1% | **8%** | 20, 21, 22 |
| 8 Tools and MCP | 10.6% | **10%** | 9, 10, 11 |

Three movements matter for planning. **Domain 2 fell by a third**, and the skills that went
with it were the ones least about Claude: requirements, the software life cycle, and the
REST, versioning and review material of chapters 15, 17 and 23. Those chapters still earn a
read, because their reasoning resurfaces inside configuration, release and resilience
scenarios, but they no longer own a skill. **Domain 4 nearly quadrupled**, so chapter 19,
now with a section on designing evaluations, is worth a tenth of the paper. **Claude Code
and prompt and context engineering grew** too, and with them chapters 5, 6, 7 and 14.

## Every Chapter, in Order, With What It Serves

| Ch | Title | Owns | Supports |
|---|---|---|---|
| 1 | What This Exam Tests That an Interview Does Not | 5.1 | |
| 2 | Four Parts to Every Call, and Three Places It Breaks | 2.4 | 2.1 |
| 3 | Messages, Streaming, Batches: Who Is Waiting Decides | 2.1 | |
| 4 | A Model Choice Is Three Numbers You Were Not Given | 5.2 | 2.3 |
| 5 | Instruction Placement Is a Trust Decision | 6.2 | |
| 6 | Schema-Valid Is Not the Same as Correct | 6.3, 6.4 | |
| 7 | The Window Is a Budget, and Everything Competes | 6.1 | |
| 8 | Cost Follows What You Resend, Not What You Ask | 5.3 | |
| 9 | The Description Is the Input, Not the Documentation | 8.1 | |
| 10 | One Server, Many Clients, Transport by Locality | 8.2 | |
| 11 | Four Mechanisms, Decided by What Must Execute | 8.3 | 3.2 |
| 12 | Known Steps Take a Chain; Unknown Ones an Agent | 1.1, 1.3 | |
| 13 | The Loop, the Harness, and What You Stop Owning | 1.2 | 1.1, 1.3 |
| 14 | Permission Modes and Where the Human Gate Goes | 3.1, 3.2 | |
| 15 | The Constraints Nobody States Decide the Design | | 2.2, 5.2 |
| 16 | Boundaries, Sessions, and Where Instructions Land | 2.2 | |
| 17 | REST, Versioning, Review: the Exam Beyond Claude | | 2.3, 2.4 |
| 18 | An Unpinned Version Is an Untracked Change | 2.3 | 5.2 |
| 19 | A Test Says It Broke; a Trace Says Where | 4.1, 4.2 | 2.4 |
| 20 | The Attack Arrives as Content You Asked For | 7.1 | |
| 21 | A Rule in a Prompt Is Not Enforcement | 7.2 | 3.2 |
| 22 | One Credential: What It Reaches, and for How Long | 7.3 | |
| 23 | Deploy Is a Phase Boundary, Not the End | | 5.2, 2.3 |

Total skills: **24**, every one owned by exactly one chapter. Domain weights sum to **100%**.

## Endnotes for this chapter

1. The December 2026 exam: 70 questions, 60 scored and 10 unscored trial items, 120 minutes, a pass mark of 720 on a 100 to 1,000 scale, scenario-based items each stating how many responses to select with no partial credit on multi-select items; domain weights of 17%, 20%, 8%, 10%, 12%, 15%, 8% and 10% for domains 1 to 8; and the skills listed per domain, all as reported against exam guide version 1.1, effective 7 December 2026. Preporato, *Claude Certified Developer - Foundations (CCDV-F): The Complete Study Guide* (accessed 2026-12-08), [https://github.com/preporato/claude-certification-guide/blob/main/ccdv-f/guide.md](https://github.com/preporato/claude-certification-guide/blob/main/ccdv-f/guide.md). The same item count, the 60 scored and 10 unscored split and the same domain weights are given in Matthew Purcell, *Claude Certified Developer – Foundations: Full Practice Question Set, December 2026 Updated Exam* (published 7 December 2026, CC BY-NC 4.0).
