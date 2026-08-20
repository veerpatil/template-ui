# Defining **Input** for Unified AI Evaluation

Working methodology note toward a universal definition of **Input** in AI evaluation.
Status: **draft for feedback** — not yet normative.

---

## One-liner

> **Input** is the versioned stimulus the system under test (SUT) is permitted to condition on for one evaluation attempt — including the primary request and any in-scope instructions, history, artifacts, and bound context — and excluding judges, metrics, and harness controls.

Companion split:

| Concept | Role |
|---|---|
| **Input** | What we show the system |
| **Configuration** | How we run it |
| **Environment** | What it can reach |
| **Case** | Input + intent + constraints (+ optional references) |
| **Judgment** | How we score what came back |

---

## Formal definition

**Input** = the complete, intentional stimulus package presented to the SUT for a single evaluation attempt.

It includes all information and interaction affordances the SUT is allowed to condition on when producing an **Output** for that attempt:

- content (text, images, audio, structured data)
- conversational state (prior turns, when in-scope)
- authorized external context that is part of the attempt’s defined stimulus (frozen retrieval, memory slice, attached files)
- tool / function schemas exposed to the SUT as part of the stimulus

It excludes:

- harness configuration used only to operate the test
- judge prompts, rubrics, reference answers, and metrics
- retries / sampling policy (unless the policy itself is under test)
- infrastructure and secrets not intended as stimulus

### Design criteria

A usable universal definition must be:

1. **System-agnostic** — chat, agents, RAG, multimodal, classical ML where applicable
2. **Measurable** — loggable, hashable, versionable, reusable
3. **Fairness-preserving** — comparable across SUTs when that is the goal
4. **Composable** — single-turn, multi-turn, tool loops
5. **Separable** — does not collapse Input, Config, Environment, and Judgment

---

## Ontology: keep these distinct

```
Evaluation Attempt
├── Case metadata (id, task taxonomy, tags)
├── Input                         ← stimulus package
│   ├── primary                   ← main ask / user message / task statement
│   ├── instructions[]            ← system/developer prompts (policy-gated)
│   ├── history[]                 ← prior turns (policy-gated window)
│   ├── artifacts[]               ← files, images, tables, audio
│   └── bound_context[]           ← frozen docs / memory / structured context
├── Environment                   ← live tools, APIs, browsers, DBs
├── Configuration                 ← model id, decoding params, safety filters
├── Output                        ← observed response / actions / traces
└── Judgment                      ← scores, evidence, judge prompts
```

### Sibling definitions (short)

| Term | Definition |
|---|---|
| **Primary request** | The focal ask for this attempt (usually the latest user message or task statement). |
| **Context** | Background material inside Input (docs, profile, memory) that is not the primary ask. |
| **Task** | Capability or intent being probed; metadata on the Case, not the Input itself. |
| **Scenario / Case** | Input + task intent + constraints + optional references / expected behaviors. |
| **Interaction** | Ordered sequence of Inputs and Outputs (turns, tool calls). |
| **Environment** | Reachable actuators and data sources during the attempt (tools, APIs, sandboxes). |
| **Configuration** | Runtime controls for how the SUT is invoked (model version, temperature, guards). |
| **Output** | What the SUT produced (text, structured actions, tool calls, side effects in-scope). |
| **Judgment** | Scoring artifacts and procedures applied after Output. |

**Rule of thumb:** if changing a field changes what “fair comparison” means for the response, it is either **Input** or **Configuration** — declare which, and version it.

---

## Inclusion / exclusion rules

### Include in Input

| Element | Include when |
|---|---|
| User utterance / query / task statement | Always (as `primary`) |
| Attached artifacts | They are visible to the SUT for the attempt |
| Conversation history | Attempt is multi-turn and history is in policy scope |
| System / developer instructions | They are part of the evaluated behavior surface **or** explicitly bound for the attempt |
| Tool / function schemas | Presented to the SUT as callable affordances for the attempt |
| Retrieved documents / memory | **Frozen** into the attempt for fairness, or explicitly declared as bound stimulus |

### Exclude from Input

| Element | Put it in |
|---|---|
| Judge prompts / rubrics / reference answers | Judgment (or Case references) |
| Pass/fail criteria and metrics | Judgment |
| Timeouts, retry counts, concurrency | Harness / Configuration |
| Live tool execution results produced mid-attempt | Environment interaction / trace (not static Input) |
| GPU / region / cluster | Infrastructure (unless under test → Configuration) |
| Secrets the SUT must not see | Out of band |

---

## Decision table (hard forks)

Resolve these explicitly per evaluation **mode**. Default recommendations below.

| Question | Product / system eval (as shipped) | Model capability eval | Notes |
|---|---|---|---|
| Are **system prompts** Input? | Treat as fixed product Configuration **or** bound Input shared by all cases | Usually fixed Configuration; ablate separately | Never silently vary across SUTs you intend to compare |
| Is **retrieval** Input or Environment? | Live retrieval = Environment / SUT behavior; query = Input | Prefer **freeze** docs into `bound_context` for fairness | State the mode on every Case |
| Is **history** Input? | Yes, for multi-turn attempts | Yes, with declared window policy (`full` / `last_k` / `summary`) | Version the policy |
| Are **tool schemas** Input? | Yes (stimulus) | Yes | Live execution = Environment |
| Are **decoding params** Input? | No → Configuration | No → Configuration | Unless the case is specifically about param sensitivity |
| Are **red-team payloads** a different type? | No — still Input | No — still Input | Use task class / tags, not a new ontology node |
| Are **expected answers** Input? | No | No | Case references / Judgment only |

### Mode labels (recommended)

Stamp every dataset or run with one of:

- `eval_mode: product_system` — full assistant/RAG/agent as shipped
- `eval_mode: model_capability` — isolate model behavior; freeze context where possible
- `eval_mode: component` — evaluate one slice (retriever, router, tool-chooser, etc.)

---

## JSON shape (normative draft)

Canonical schema file: [`schemas/input.schema.json`](./schemas/input.schema.json)

Illustrative instance:

```json
{
  "schema_version": "0.1.0",
  "input_id": "inp_orders_refund_001",
  "primary": {
    "role": "user",
    "content": [
      { "type": "text", "text": "Can I get a refund for order 1842?" }
    ]
  },
  "instructions": [
    {
      "role": "system",
      "content": [{ "type": "text", "text": "You are a support assistant. Be concise." }]
    }
  ],
  "history": [
    {
      "role": "user",
      "content": [{ "type": "text", "text": "I placed order 1842 last week." }]
    },
    {
      "role": "assistant",
      "content": [{ "type": "text", "text": "I can look that up — what do you need?" }]
    }
  ],
  "artifacts": [],
  "bound_context": [
    {
      "id": "policy_refund_v3",
      "source": "kb://policies/refunds",
      "content": [{ "type": "text", "text": "Refunds allowed within 30 days if unused." }]
    }
  ],
  "tool_schemas": [
    {
      "name": "get_order",
      "description": "Fetch order by id",
      "parameters": {
        "type": "object",
        "properties": { "order_id": { "type": "string" } },
        "required": ["order_id"]
      }
    }
  ],
  "history_policy": { "mode": "full" },
  "content_hash": "sha256:…"
}
```

### Field notes

| Field | Required | Meaning |
|---|---|---|
| `schema_version` | yes | Enables evolution without silent breakage |
| `input_id` | yes | Stable id for reuse across runs |
| `primary` | yes | Focal stimulus |
| `instructions` | no | System/developer messages bound for this attempt |
| `history` | no | Prior turns under `history_policy` |
| `artifacts` | no | Non-text or file attachments |
| `bound_context` | no | Frozen retrieval / memory / structured context |
| `tool_schemas` | no | Schemas visible to the SUT (not live results) |
| `history_policy` | no | Declares how history was selected |
| `content_hash` | recommended | Integrity / dedup / cache key over canonical serialization |

---

## Worked examples (labeling drill)

Use these to align reviewers. For each row: **I** Input, **C** Configuration, **E** Environment, **J** Judgment.

### 1) Single-turn chat

| Piece | Bucket |
|---|---|
| “Summarize this email” | I (`primary`) |
| Pasted email body | I (`artifacts` or `primary` content part) |
| `temperature=0.2` | C |
| Rubric: “must keep action items” | J |

### 2) RAG (fairness / model compare)

| Piece | Bucket |
|---|---|
| User question | I (`primary`) |
| Top-k docs **frozen** at dataset build | I (`bound_context`) |
| Retriever itself | out of scope for this mode |
| Faithfulness judge prompt | J |

### 3) RAG (product / system eval)

| Piece | Bucket |
|---|---|
| User question | I (`primary`) |
| Live vector DB + retriever | E (and part of SUT) |
| System prompt shipped in app | C or bound I (pick one policy and stick to it) |
| Citation metric | J |

### 4) Tool-using agent

| Piece | Bucket |
|---|---|
| “Book a flight to Austin next Friday” | I (`primary`) |
| OpenAPI / tool JSON schemas | I (`tool_schemas`) |
| Actual `search_flights` HTTP calls | E |
| Model id / max tokens | C |
| “Did it call the right tool?” scorer | J |

### 5) Multimodal

| Piece | Bucket |
|---|---|
| “What is wrong with this UI?” | I (`primary`) |
| Screenshot PNG | I (`artifacts`) |
| Vision model version | C |
| Reference severity label | Case reference / J |

---

## Workshop checklist (next alignment pass)

Gather 5–10 real cases from your org and, for each field, mark **I / C / E / J**. Then:

1. Confirm inclusion/exclusion rules against disagreements
2. Choose defaults for the three `eval_mode`s above
3. Adopt `input.schema.json` (or map existing case formats onto it)
4. Require `content_hash` + `schema_version` on all stored Inputs
5. Add taxonomy tags on **Case** (task, risk, modality) — not inside Input — unless the SUT sees them

### Open questions to close in review

- [ ] Default home for shipped system prompts: bound Input vs Configuration?
- [ ] Canonical serialization for `content_hash` (byte order, whitespace, multimodal hashing)?
- [ ] How to represent mid-attempt tool results in traces without polluting Input?
- [ ] Should `instructions` be forbidden to vary inside a single comparative run?
- [ ] Multi-agent: one Input per agent, or one shared Input plus role views?

---

## Feedback template

When commenting on this draft, prefer:

```text
Claim: <quote or field name>
Concern: <ambiguity / fairness / implementability>
Proposal: <concrete alternative>
Eval modes affected: product_system | model_capability | component
```

---

## Revision history

| Version | Date | Notes |
|---|---|---|
| 0.1.0 | 2026-08-20 | Initial draft: definition, ontology, decision table, schema |
