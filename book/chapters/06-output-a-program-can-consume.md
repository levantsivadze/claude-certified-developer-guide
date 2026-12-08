# Chapter 6: Schema-Valid Is Not the Same as Correct

**Summary**: *A schema tells you the response arrived with the right fields carrying the right types. It says nothing about whether the numbers in those fields are true. Well formed, confidently worded and wrong is a common state, and no validator distinguishes it from well formed and right. This chapter covers the four things belonging between the model and your database: fixing the shape at generation, checking the response on receipt, parsing it so it survives surprises, and verifying content against something the model did not produce.*

> **December 2026 blueprint.** Owns **6.3** Structured Output and Defensive Parsing (Domain 6, Prompt and Context Engineering, 15%) and **6.4** Grounding and Source Citation (Domain 6, Prompt and Context Engineering, 15%). See the coverage map.

## A Response Can Satisfy Every Rule You Wrote and Still Be Wrong

Suppose a reporting pipeline lifts figures out of filings into a ledger. Responses come back as JSON, **every field present**, **every type matching**, the wording around each number calm and specific. Nothing raises anything, for weeks. Then a **reconciliation** turns up several figures that were **plausible, well formed and wrong**.

Go looking for the check that should have caught it. Every check there was **reading form**: the validator asked whether `revenue` was a number, and it was. **Nothing asked** whether it was the **right one**.

That gap is worth naming. Any check you can run answers one of two questions. The **shape question** asks whether the response is addressable: **fields present**, **types right**, values inside the **permitted set**. The **truth question** asks whether those fields **match the world**. Constrained generation, schema validation and defensive parsing answer the first, completely and cheaply. **Not one touches the second**.

**Validity read as verification** is the anti-pattern, and it survives review because the **green check is real**. Something was genuinely verified. It was the **shape**.

## A Prompt Asks for a Shape; a Grammar Removes the Alternatives

Chapter 5 covered asking for a format in the prompt, and that works most of the time. An **instruction holds** on the **inputs you tested** and slips on the one you did not.

Structured outputs close the gap in the API rather than in the wording. You supply a **JSON Schema**, a grammar compiled from it constrains generation, and a response **violating the schema cannot be produced** at all.<sup>[1]</sup> `output_config.format` with `type: "json_schema"` **binds the final response**, `strict: true` on a tool definition **binds tool names** and inputs, and either or both can run in one request.<sup>[1]</sup> Chapter 9 owns the tool half; this chapter owns what comes back.

The difference from a prompt-level request is **not degree**. **Constraining generation removes the failure class**; **hardening the parser** changes only how **loudly the consumer fails**.

Every cost of that guarantee follows from the grammar. Compiling one adds **latency** on the first call with a new schema, so a schema held still is **cheaper** than one **rebuilt per tenant**, and every request then carries an **added system prompt** describing the format. A **schema too complex to compile** is refused outright, and optional fields are most of what makes one complex.<sup>[1]</sup>

**Prefilling the assistant turn** was the old way to force a shape, and **structured outputs** are its documented replacement on **Claude 4.6 and later**.<sup>[2]</sup>

Agents get the same mechanism one level up. The **Agent SDK validates** the result against your schema, **re-prompts on a mismatch**, and gives up with the subtype `error_max_structured_output_retries`.<sup>[3]</sup> A quieter failure sits beside it: a run can **end with subtype `success`** and **no `structured_output`** at all.<sup>[3]</sup>

## Three Documented Ways a Guaranteed Schema Hands You Something Else

**Constrained decoding** guarantees generation, not every response object that reaches the parser. Three documented exceptions arrive as an **ordinary 200**.

| The exception | What the receiving code does |
|---|---|
| A safety refusal, `stop_reason` of `refusal`, arriving as a `200` rather than an error<sup>[4]</sup> | Branch before parsing; on some models, retry the request elsewhere<sup>[4]</sup> |
| The output ceiling reached, `stop_reason` of `max_tokens`, structure cut mid-object<sup>[1]</sup> | Raise the ceiling and retry rather than salvage a fragment<sup>[1]</sup> |
| An enum in different capitalisation, completing with no error and no special `stop_reason`<sup>[1]</sup> | Compare enums case-insensitively; never define two differing only in case<sup>[1]</sup> |

The last teaches the chapter's point twice: **nothing reports anything**, and a value your **code switches on matches no branch**.

## Validation on Receipt Needs a Destination for the Failure

Validating means running the response against the schema in your own process, on arrival, before anything downstream sees it. That sounds redundant, and it is not. Several **SDKs strip constraints** such as `minimum` and `maxLength` before sending, so Claude sees a simplified schema while your **code still enforces the originals**.<sup>[1]</sup> The range rule is enforced on receipt.

Where the failure goes matters more than the check, because one with **no destination** is a crash with extra steps. Retry the call, **reject the record** into a queue somebody works, or **route it to a person**.

Choosing between those needs **categories** rather than a number. A pipeline routing on one **global threshold** has flattened three situations onto one axis: an **optional field genuinely absent**, a **required field too poor to read**, a **document never in scope**. **No cut separates them**. Name the three, exemplify each, and route on the category.

## Defensive Parsing Survives the Unexpected and Still Reports It

Two failures bracket this. **Crashing on anything unfamiliar** is the outage you were asked to prevent. **Dropping whatever fails to conform** is worse: the **pipeline reports success** and the **records stay invisible**. The **silent drop** is the anti-pattern, attractive because it makes the alert stop.

Graceful means both halves. The **malformed case survives**, and every rejection leaves a **log line**, a metric and the payload, so the rate is a number somebody can see.

| The surprise | What survives it |
|---|---|
| A field you did not expect | Ignore it, record that it arrived. A new field is how a producer announces a change |
| A value that is missing | Keep absent, null and empty as three states. Collapsing them invents information |
| A type that does not match | Convert where the conversion is exact, reject where it is a guess. A string that fails to become a number is a rejection, never a zero |

The same discipline runs the other way, where your code feeds the model. A tool that **swallows its failure** and returns an **empty result** gets read as valid data, and the model **reasons confidently on nothing**. Mark it so the turn carries the failure, and catch the SDK's **typed exception classes** rather than matching error text.<sup>[5]</sup>

## A Check Only Counts If Its Truth Comes From Outside the Model

Now the **truth question**. The tempting answers to it share one defect.

Ask for a **self-reported confidence score** and one **generation rates another**, with no new information arriving in between. That rating runs highest where the estimate is most **confidently mistaken**, which is the case you wanted it for. Sample the prompt several times and take the majority, and a **stable error converges** as smoothly as a right answer does. Anthropic documents **best-of-N** as a way to notice **inconsistency** across outputs, which is a signal that something may be wrong.<sup>[6]</sup> **Agreement** is **not the reverse signal**, though it gets read as one constantly. Move to a **stronger model** and the error rate falls while the **class of failure stays**, **undetected** by anything downstream.

**Correlated verification** is the name for all four. The rule underneath is short enough to carry. A **check catches a confident wrong answer** only when its own **correctness** rests on something **established outside the model**.

That points at **unglamorous work**, and the work is the answer.

- **Recompute derived values** in code and compare. **Arithmetic** is the cheapest **independent authority** you own.
- **Cross-check totals and identifiers** against the source records, which is where a figure lifted from a filing meets the filing.
- **Enforce range and consistency rules** drawn from the **domain** rather than from the response.
- Route every violation to **human review** instead of **retrying** until the check passes.

Two documented techniques narrow the problem beforehand. **Restricting Claude to the supplied documents** rather than its general knowledge cuts the class of claims that have **no source** at all,<sup>[6]</sup> and **citations return the exact passages** supporting each claim so a person or a program can check them.<sup>[7]</sup>

**Provenance belongs in the schema** for the same reason the figures do. Somebody acting on a claim needs its support as addressable fields answering four questions. What kind of **source** was it. Which **passage or returned value** does it rest on. When was that **observed**. Has anybody **checked** it. Compressing that into a tidier narrative removes what the reviewer came for. **Attaching the raw transcript** instead hands every reviewer the same reconstruction job.

One mirror case is worth holding. When two **credible sources disagree**, a single confident answer gets **manufactured rather than found**. **Averaging invents** a third figure nobody reported, **keeping the larger** one calls a preference a finding, and **searching until something backs** one of them is a hunt whose verdict was fixed before it began. Carry both, attributed, with the **conflict marked**. An output that **represents the disagreement** is the accurate one.

## Grounding Needs a Source, a Way to Decline, and a Request That Can Carry Both

A grounded answer rests on three things, and dropping any one of them produces a fluent answer with nothing under it.

The first is a **source that actually arrived**. Ask the model to answer "from the passages below" when retrieval returned nothing and it is given an instruction with no material to satisfy it. What comes back still reads like an answer. Chapter 19 places that failure: the model's input was **incomplete**, so the fault sits in the **step that built the input**, not in the model.

The second is **permission to decline**. Anthropic's first documented technique against hallucination is to let Claude **admit uncertainty**: say outright that "I don't have enough information" is an acceptable answer.<sup>[9]</sup> A grounded design that never names the **not-found path** has quietly told the model that an answer is always expected. Name the path, and make your code **detect empty retrieval** before the call, so the model is never asked to answer from nothing in the first place.

The third is a **check a program can run**. The **citations** feature returns the passage behind each claim with a pointer into the supplied document, and because the API parses those pointers itself they are **guaranteed to point at real locations** in what you sent. A quote the model typed into a schema field carries no such guarantee.<sup>[8]</sup> The extracted `cited_text` is also **not billed as output tokens**.<sup>[8]</sup>

Two documented rules decide how the request is built, and both surface as a **`400`** rather than as a quality problem. **Citations and structured outputs cannot share a request.** Enable citations on any document and also set `output_config.format`, and the API rejects the call, because citation blocks interleave with text in a way a strict JSON grammar cannot.<sup>[8]</sup> And citations are **all or none** across a request's documents: you cannot mix documents with citations enabled and documents without.<sup>[8]</sup>

So when a design needs **verifiable sources** and a **machine-readable shape** at once, one of them has to move. Keep citations on the documents and carry the not-found case in plain instructions, or keep the schema and accept that the quotation field holds **generated text** your own code must check against the source. Asking for both in one request is not an option, whatever the retry policy.

## How Wrong Answers Are Built on This Material

Wrong answers here describe **real engineering**, and somebody has shipped every one. **Four assumptions** produce most of them.

- **Shape offered against a truth problem**. The **output validated** and was **wrong anyway**, and the option adds a **schema**, a **stricter validator** or a **better prompt**. All three answer a question about **parse failures nobody asked**.
- A **check drawn from the process** it is checking. **Self-reported confidence**, **majority vote**, **self-grading**, a **larger model**. Each fails where the **answer fails**, the only place it was needed.
- **Cooperation requested where enforcement is available**. Asking for **JSON**, asking **more firmly**, **retrying** until something parses. **None fixes the boundary**, none detects being ignored.
- A **failure removed from view** rather than from the **system**. **Dropping non-conforming output** quietly, **coercing an absent value** into a present one, **deleting the source** that disagrees. The symptom stops and **nothing improved**.

| When the scenario says | The answer is usually | The trap is usually |
|---|---|---|
| Output validates and is wrong anyway | Recompute or cross-check outside the model, route violations to a person | A stronger model, a stricter schema, a model-filled confidence field |
| The format varies between calls and a program consumes it | Constrain generation to a declared schema, then validate on receipt | A regular expression over today's formatting, or a firmer prompt |
| Code crashes on an unexpected field, a missing value or a wrong type | Parse defensively: survivable, and still visible | Dropping non-conforming output silently, or leaving the crash |
| Credible sources disagree, or a claim must support somebody else's decision | Carry conflict and provenance as fields: source, excerpt, timestamp, verification state | Averaging, keeping the larger, or a narrative the reviewer reassembles |
| Extraction routes everything on one confidence threshold | Name and exemplify the outcomes: absent-optional, unreadable-required, out of scope | One global cut, or retrying until every field fills |
| The response is refused, truncated, or oddly cased | Branch on `stop_reason` before parsing; compare enums case-insensitively | Treating any `200` as a successful generation |
| Answers must show the exact supporting passage and admit when the documents are silent | Citations on every document, with the not-found answer stated as acceptable | A schema field where the model types its own quotation, or citations plus `output_config.format` in one request |
| Retrieval came back empty and the model answered anyway | Detect the empty result before the call and give the model a way to say nothing was found | A stronger model, or a validator on the invented answer |

One habit transfers past the table. For any option offered as a **reliability fix**, ask what it would take for the output to be **wrong and still pass** it. If **nothing outside the model** was consulted, it answers the **shape question**.

## Worked Examples From the December 2026 Practice Set

The 5 scenarios below are adapted from Matthew Purcell's *Claude Certified Developer – Foundations: Full Practice Question Set, December 2026 Updated Exam*, used under the Creative Commons Attribution-NonCommercial 4.0 licence (CC BY-NC 4.0). The organisations are fictional and come from that set; the wording has been shortened, and the reasoning ties each answer back to this chapter. These are practice items written by a third party, not questions from the exam. Read the scenario and choose before reading the answer.

### Practice 2.8: A Required Field for a Date That Does Not Exist

An extraction service at Thistle HR uses structured outputs with `termination_date` as a required string. About 30% of contracts are open-ended and have no termination date, and for those the service returns plausible dates that appear nowhere in the document. Which schema decision addresses the cause?

- **A.** Remove the schema, ask for free text, and extract the date by regular expression.
- **B.** Add a field description telling the model to copy the date exactly as written.
- **C.** Allow `termination_date` to be null, and tell the model to return null when no date is stated.
- **D.** Add a required confidence field and filter low-confidence dates downstream.

**Answer: C.** A required, non-nullable field **guarantees a value is produced** even when the source has none. Constrained generation fills the slot. Giving the model a legitimate way to say "absent" removes the pressure to invent one, which is why this chapter keeps an optional field genuinely absent as a category of its own.

**The others.** A throws away reliable parsing to fix one field's definition. B still forces a string for contracts with nothing to copy. D adds a self-reported number, itself generated text, and still forces a date to exist.

### Practice 6.1: JSON Requested in the Prompt

A legacy integration at Mallee Couriers asks for JSON in the prompt rather than using structured outputs, and cannot change that this quarter. About 3% of responses wrap the JSON in a code fence or put a sentence before it, and `json.loads` fails. A further 0.5% parse but lack a required field, which crashes the dispatch system. Which handling best protects it?

- **A.** Add "Return ONLY valid JSON" in capitals and parse directly.
- **B.** Catch parse errors and missing fields, and fill the record with defaults.
- **C.** Extract the JSON object from the text, validate it against the schema, and retry once before using a fallback.
- **D.** Remove the first and last lines of every response before parsing, and log failures.

**Answer: C.** Without constrained decoding, valid JSON is **likely but not guaranteed**. The application has to extract, validate and give each failure a destination: a bounded retry that tells the model what was wrong, then a fallback path. This is "validation on receipt needs a destination for the failure".

**The others.** A lowers the failure rate and leaves the system exposed to the rest. B turns a visible failure into a plausible-looking wrong record. D handles one wrapping pattern, corrupts responses that were clean, and ignores missing fields.

### Practice 6.7: Structured Output That Still Fails to Parse

An order parser at Verdigris Art Supply requests JSON with `output_config.format` and passes the text straight to `json.loads`. About 1% of requests raise a parse error. The logs show HTTP 200, with `stop_reason` `max_tokens` in most of them and `refusal` in the rest. What protects the downstream code?

- **A.** Add `strict: true` to the schema in `output_config.format`.
- **B.** Check `stop_reason` before parsing, with separate handling for `max_tokens` and refusal.
- **C.** Wrap `json.loads` in a try/except that returns an empty order on failure.
- **D.** Instruct that every response must be a complete, valid JSON object.

**Answer: B.** Structured outputs guarantee schema-valid JSON only for responses that **complete normally**. A response cut off by the output cap or ended by a refusal can break the schema, which makes these two of the "three documented escapes". Read `stop_reason` first.

**The others.** A misplaces a tool-definition setting and cannot complete a truncated or refused response. C turns a failed parse into a silently empty order. D asks for something the output cap and a refusal both override.

### Practice 6.8: A Quantity of Minus Three

A purchasing agent at Dunmore Dairy returns orders through structured outputs, with quantity as an integer and `delivery_date` as a string. Every response parses, yet the warehouse has received a quantity of -3 and a delivery date in 2019. A developer plans to add `minimum: 1` to the schema and close the ticket. What protects the downstream system?

- **A.** Tell the model in the system prompt that quantities are positive and dates are in the future.
- **B.** Validate ranges and dates in application code after parsing, and reject or retry failures.
- **C.** Declare `delivery_date` with `format: date` and treat any parsing response as valid.
- **D.** Add `minimum: 1` and rely on it.

**Answer: B.** A schema guarantees **structure and types, not sense**. Range keywords such as `minimum` are not enforced by constrained decoding (the SDKs strip them and validate on your side), so business rules belong in code before the data moves on.

**The others.** A improves the odds and leaves the warehouse unprotected. C constrains the date's shape, not whether it is in the future, and leaves quantity unchecked. D relies on a keyword that is not part of constrained decoding.

### Practice 6.9: Citations and a Schema in One Request

A compliance assistant at Oakhurst Advisory must answer from three supplied policy PDFs, show the exact passage behind each statement, and say so when the PDFs do not contain the answer. The first attempt enables citations on the documents and also sets `output_config.format` to a JSON schema. The API returns 400. Which design meets the requirements?

- **A.** JSON format without citations, with a schema field for the supporting quotation.
- **B.** Both features, with citations on only one of the three documents.
- **C.** Citations on every document, no JSON format, and an instruction to say when the answer is absent.
- **D.** Both features, retried with exponential backoff.

**Answer: C.** Citations tie each claim to an exact passage in the supplied documents, which is what makes grounding checkable. They **cannot be combined with structured outputs**, and the "not found" path has to be stated explicitly. See the grounding section of this chapter.

**The others.** A returns quotations the model typed, unverified against the source. B breaks the all-or-none rule and keeps the incompatible format. D retries a request that is invalid by design.

## What to Remember

- Every check answers the **shape question**, meaning **fields, types and permitted values**, or the **truth question**, meaning whether **content matches the world**. **Schema validation**, **constrained generation** and **defensive parsing** answer only the first.
- **Structured outputs** compile your **JSON Schema into a grammar** that constrains generation, so **violating output cannot be produced**. `output_config.format` **binds the final response**, `strict: true` **binds tool names** and inputs.
- **Constraining generation removes the failure class**; **parsing harder** changes only how **loudly the consumer fails**. A **prompt-level format request** holds on the inputs you tested and **slips** on the one you did not. The grammar costs **first-call latency**, an **added system prompt**, and **refusal** of a **schema too complex to compile**.
- **Three documented escapes** return `200` without usable structure: a **refusal**, a **`max_tokens` truncation**, and an **enum in different capitalisation** carrying **no error** and no special `stop_reason`. **Read `stop_reason`** before content, and **compare enums** case-insensitively.
- **SDKs strip range and length constraints** from the **schema** they send, so your own **validation on receipt** enforces them. A validation failure **needs a destination**: **retry**, **reject** into a queue, or **route** to a person. Choose by **named category**, because **absent-but-optional, unreadable-but-required and out-of-scope** are outcomes **no confidence number separates**.
- **Defensive parsing survives** the surprise and still reports it: **tolerate unknown fields**, keep **absent, null and empty** distinct, **reject a type mismatch** rather than coercing a guess, **log every rejection**. The **silent drop** is the worse failure, since the **pipeline reports success** while **records disappear**.
- A check **catches a confident wrong answer** only when its own correctness rests on something **established outside the model**. **Self-reported confidence**, **majority vote** and a **bigger model** all fail where the **answer itself fails**.
- Independent verification is **arithmetic and lookups**: **recompute derived values**, **cross-check totals** against source records, enforce **domain range rules**, send violations to **human review**. **Provenance** is a field: **source type, excerpt, timestamp, verification state**. Conflicting credible sources are carried with the **conflict marked**, because **averaging invents a number** nobody reported.
- **Grounding takes three things**: a **source that actually arrived**, **permission to say "not found"**, and **citations** a program can check. Citations are **guaranteed to point** into the supplied documents; a model-typed quotation is not. **Citations and `output_config.format` in one request return a `400`**, and citations are **all or none** across a request's documents.

## Endnotes for this chapter

1. Structured outputs constrain Claude's responses to follow a specific schema by compiling the JSON schema into a grammar used for constrained sampling, so that responses violating the schema cannot be generated; `output_config.format` with `type: "json_schema"` controls the response format and `strict: true` guarantees schema validation on tool names and inputs, and the two may be used independently or together in one request; the compiled schema is temporarily cached, so a first call on a new schema carries the compilation; when structured outputs are in use Claude automatically receives an additional system prompt explaining the expected output format; explicit limits apply to the number of strict tools, optional parameters and parameters using union types, with a `400` error reading "Schema is too complex for compilation" beyond them, and each optional parameter roughly doubles a portion of the grammar's state space, so the documented mitigations include reducing optional parameters and simplifying nested structures; schema compliance is not guaranteed on a refusal (`stop_reason: "refusal"`) or on reaching the token limit (`stop_reason: "max_tokens"`, for which the documented response is to retry with a higher `max_tokens`); enum and const capitalisation is not guaranteed, the response completes normally with no error and no special `stop_reason`, and the guidance is to compare enum values case-insensitively and avoid enum values differing only in capitalisation; several SDKs transform schemas by removing constraints such as `minimum`, `maximum`, `minLength` and `maxLength` and adding `additionalProperties: false`, so that Claude receives a simplified schema while your code still enforces all constraints through validation. Anthropic, *Structured outputs* (Claude Platform Docs, accessed 2026-09-09), [https://platform.claude.com/docs/en/build-with-claude/structured-outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

2. Claude 4.6 and later models do not support prefilling assistant messages, and a request whose last assistant message is a prefill returns a `400` `invalid_request_error`; the documented alternatives are structured outputs on models that support them, system prompt instructions, or `output_config.format`. Anthropic, *Claude API errors* (Claude Platform Docs, accessed 2026-09-09), [https://platform.claude.com/docs/en/api/errors](https://platform.claude.com/docs/en/api/errors)

3. The Agent SDK accepts an `outputFormat` or `output_format` option of `type: "json_schema"` with a JSON Schema, validates the agent's output against that schema and re-prompts on a mismatch, and returns a result subtype of `error_max_structured_output_retries` when no valid output remains after the retry limit; a result can also end with subtype `success` and no `structured_output` value, for example when the run completes without the agent producing a structured output, and that case should also be treated as a failure. Anthropic, *Get structured output from agents* (Claude Code Docs, accessed 2026-09-09), [https://code.claude.com/docs/en/agent-sdk/structured-outputs](https://code.claude.com/docs/en/agent-sdk/structured-outputs)

4. Every Messages API response includes a `stop_reason` field indicating why Claude stopped generating, and it should be checked in response handling to decide whether to use the response as-is, continue, retry, or fall back; a refusal is returned by safety classifiers as a normal HTTP `200` response with `stop_reason` of `refusal` rather than as an error, and a refused request on some models can usually be served by retrying on another Claude model; `stop_reason` values are distinct from errors, which indicate failures in processing the request. Anthropic, *Stop reasons and fallback* (Claude Platform Docs, accessed 2026-09-09), [https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)

5. The official SDKs raise typed exceptions rather than returning raw JSON, and the documented guidance is to catch the SDK's typed classes rather than string-matching error messages, handling the most specific classes first. Anthropic, *Claude API errors* (Claude Platform Docs, accessed 2026-09-09), [https://platform.claude.com/docs/en/api/errors](https://platform.claude.com/docs/en/api/errors)

6. Documented techniques for minimising hallucinations include best-of-N verification, running Claude through the same prompt multiple times and comparing outputs on the basis that inconsistencies across outputs could indicate hallucinations; chain-of-thought verification; iterative refinement; and external knowledge restriction, explicitly instructing Claude to use only information from provided documents rather than its general knowledge. Anthropic, *Reduce hallucinations* (Claude Platform Docs, accessed 2026-09-09), [https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)

7. Citations ground responses in supplied source documents and return the exact passages that support each claim, so the sources behind a response can be tracked and verified. Anthropic, *Citations* (Claude Platform Docs, accessed 2026-09-09), [https://platform.claude.com/docs/en/build-with-claude/citations](https://platform.claude.com/docs/en/build-with-claude/citations)

8. Citations are enabled by setting `citations.enabled=true` on each document, and a request cannot mix documents that have citations enabled with documents that do not; because the API parses citations and extracts `cited_text` directly, citations are guaranteed to contain valid pointers to the provided documents, and `cited_text` does not count toward output tokens; citations cannot be used together with structured outputs, so enabling citations on any user-provided document (`document` or `search_result` blocks) while also including `output_config.format` returns a 400 error, because citations require interleaving citation blocks with text output, which is incompatible with the strict JSON schema constraints of structured outputs. Anthropic, *Citations* (Claude Platform Docs, accessed 2026-12-08), [https://platform.claude.com/docs/en/build-with-claude/citations](https://platform.claude.com/docs/en/build-with-claude/citations)

9. The documented basic strategies for reducing hallucinations begin with allowing Claude to say "I don't know", explicitly giving it permission to admit uncertainty, alongside using direct quotes for factual grounding and verifying claims with citations, retracting any claim for which no supporting quote can be found. Anthropic, *Reduce hallucinations* (Claude Platform Docs, accessed 2026-12-08), [https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
