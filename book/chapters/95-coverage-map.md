# Coverage Map

**Summary:** *Every skill on the published exam blueprint, its weight, and the chapter that covers it. Use it to find the chapter behind a weak spot instead of reading in order. The blueprint gives a weight for each skill, not just each domain, so it's worth a few minutes deciding where to spend your study time.*

## Domain 1: Agents and Workflows

| Skill | Weight | Owned by |
|---|---|---|
| **1.1** Agent Architecture | 4.5% | Chapter 12, *Known Steps Need a Chain; Unknown Steps Need an Agent* |
| **1.2** Agent Construction with Claude | 5.3% | Chapter 13, *The Loop, the Harness, and What You Stop Owning* |
| **1.3** Agent Patterns and Frameworks | 4.9% | Chapter 12, *Known Steps Need a Chain; Unknown Steps Need an Agent* |

## Domain 2: Applications and Integration (20%)

| Skill | Owned by | Also supports |
|---|---|---|
| **2.1** Understanding Requirements | 3.4% | Chapter 15, *The Constraints Nobody Mentions Decide the Design* |
| **2.2** Systems Life Cycle | 2.8% | Chapter 23, *Deploy Is a Phase Boundary, Not the End* |
| **2.3** Claude API Mechanics | 6.8% | Chapter 3, *Messages, Streaming, Batches: Who Is Waiting Decides* |
| **2.4** Software Engineering Foundations | 7.4% | Chapter 17, *REST, Versioning, Review: the Exam Beyond Claude* |
| **2.5** Claude Application Design | 8.6% | Chapter 16, *Boundaries, Sessions, and Where Instructions Land* |
| **2.6** Configuration Management | 4.1% | Chapter 18, *An Unpinned Version Is an Untracked Change* |

## Domain 3: Claude Code (8%)

| Skill | Owned by | Also supports |
|---|---|---|
| **3.1** Claude Code Operation | 3.1% | Chapter 14, *Permission Modes, and Where the Human Check Goes* |

## Domain 4: Eval, Testing, and Debugging (10%)

| Skill | Owned by | Also supports |
|---|---|---|
| **4.1** Evaluation Design | Chapter 19, *A Test Says It Broke; a Trace Says Where* | |
| **4.2** Failure-Mode Diagnosis | Chapter 19, *A Test Says It Broke; a Trace Says Where* | |

## Domain 5: Model Selection and Optimization (12%)

| Skill | Owned by | Also supports |
|---|---|---|
| **5.1** LLM Fundamentals | 5.2% | Chapter 1, *What This Exam Tests That an Interview Doesn't* |
| **5.2** Technical Fundamentals | 6.1% | Chapter 2, *Four Parts to Every Call, and Three Places It Breaks* |
| **5.3** Model Selection and Tradeoffs | 2.7% | Chapter 4, *Choosing a Model Starts With Three Numbers* |
| **5.4** Cost and Token Management | 2.8% | Chapter 8, *Cost Comes From What You Resend, Not What You Ask* |

## Domain 6: Prompt and Context Engineering (15%)

| Skill | Owned by | Also supports |
|---|---|---|
| **6.1** Context Engineering | 3.8% | Chapter 7, *The Context Window Is a Budget, and Everything Competes for It* |
| **6.2** Prompt Engineering | 4.6% | Chapter 5, *Where You Put an Instruction Is a Trust Decision* |
| **6.3** Output Handling | 2.6% | Chapter 6, *Valid Format Doesn't Mean Correct* |

## Domain 7: Security and Safety (8%)

| Skill | Owned by | Also supports |
|---|---|---|
| **7.1** Prompt Injection and Jailbreak Defense | Chapter 20, *The Attack Arrives as Content You Asked For* | |
| **7.2** Deterministic Guardrails and Least Privilege | Chapter 21, *A Rule in a Prompt Is Not Enforcement* | |
| **7.3** API Key and Credential Handling | Chapter 22, *One Credential: What It Reaches, and for How Long* | |

## Domain 8: Tools and MCP (10%)

| Skill | Owned by | Also supports |
|---|---|---|
| **8.1** Tool Implementation | 4.4% | Chapter 9, *The Tool Description Is Input, Not Documentation* |
| **8.2** MCP Server Development | 2.1% | Chapter 10, *One Server, Many Clients, Transport Chosen by Location* |
| **8.3** Agentic Customization | 4.1% | Chapter 11, *Four Mechanisms, Chosen by What Has to Run* |

## Where the Weight Is, and Where It Moved

The chapters follow the order you meet decisions in real work, not the blueprint, so a domain is spread across several chapters. If your time is limited, let these numbers decide where it goes. Domain 2 is worth about thirteen times Domain 4.

| Domain | Weight | Chapters covering it |
|---|---|---|
| 1 Agents and Workflows | **14.7%** | 12, 13 |
| 2 Applications and Integration | **33.1%** | 3, 15, 16, 17, 18, 23 |
| 3 Claude Code | **3.1%** | 14 |
| 4 Eval, Testing, and Debugging | **2.6%** | 19 |
| 5 Model Selection and Optimization | **16.8%** | 1, 2, 4, 8 |
| 6 Prompt and Context Engineering | **11.0%** | 5, 6, 7 |
| 7 Security and Safety | **8.1%** | 20, 21, 22 |
| 8 Tools and MCPs | **10.6%** | 9, 10, 11 |

## Every Chapter, in Order, With What It Owns

The other direction: for when you're in a chapter and want to know which skills it covers.

| Ch | Title | Skills | Exam weight |
|---|---|---|---|
| 1 | What This Exam Tests That an Interview Doesn't | 5.1 | 5.2% |
| 2 | Four Parts to Every Call, and Three Places It Breaks | 5.2 | 6.1% |
| 3 | Messages, Streaming, Batches: Who Is Waiting Decides | 2.3 | 6.8% |
| 4 | Choosing a Model Starts With Three Numbers | 5.3 | 2.7% |
| 5 | Where You Put an Instruction Is a Trust Decision | 6.2 | 4.6% |
| 6 | Valid Format Doesn't Mean Correct | 6.3 | 2.6% |
| 7 | The Context Window Is a Budget, and Everything Competes for It | 6.1 | 3.8% |
| 8 | Cost Comes From What You Resend, Not What You Ask | 5.4 | 2.8% |
| 9 | The Tool Description Is Input, Not Documentation | 8.1 | 4.4% |
| 10 | One Server, Many Clients, Transport Chosen by Location | 8.2 | 2.1% |
| 11 | Four Mechanisms, Chosen by What Has to Run | 8.3 | 4.1% |
| 12 | Known Steps Need a Chain; Unknown Steps Need an Agent | 1.1, 1.3 | 9.4% |
| 13 | The Loop, the Harness, and What You Stop Owning | 1.2 | 5.3% |
| 14 | Permission Modes, and Where the Human Check Goes | 3.1 | 3.1% |
| 15 | The Constraints Nobody Mentions Decide the Design | 2.1 | 3.4% |
| 16 | Boundaries, Sessions, and Where Instructions Land | 2.5 | 8.6% |
| 17 | REST, Versioning, Review: the Exam Beyond Claude | 2.4 | 7.4% |
| 18 | An Unpinned Version Is an Untracked Change | 2.6 | 4.1% |
| 19 | A Test Says It Broke; a Trace Says Where | 4.1 | 2.6% |
| 20 | The Attack Arrives as Content You Asked For | 7.1 | 3.2% |
| 21 | A Rule in a Prompt Is Not Enforcement | 7.2, 7.3 | 3.3% |
| 22 | One Credential: What It Reaches, and for How Long | 7.4 | 1.6% |
| 23 | Deploy Is a Phase Boundary, Not the End | 2.2 | 2.8% |

Total skills: **25**, every one owned by exactly one chapter. The weights sum to **100.0%**.

