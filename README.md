# Intent-Driven Development: tell the AI *what*, not *how*

Most of us started with AI coding tools by writing prompts: *"Create a REST connector that calls this URL, maps the response to this class, and puts it in a Data Page…"* It works, sometimes. But a prompt mixes the goal with half-remembered implementation details. Anything you leave out, the AI either asks about or quietly guesses.

**Intent-driven development** turns that around. You state the *outcome*, the *constraints* and the *inputs* in a structured way. The AI works out the implementation.

## Prompt vs. intent

| | Prompt-driven | Intent-driven |
|---|---|---|
| You provide | Instructions in free text | A goal, constraints and inputs |
| AI behaviour | Asks follow-up questions or guesses | Plans, then builds |
| Consistency | Depends on who writes the prompt | Same structure every time |
| Review | "Did it do what I said?" | "Did it meet the intent?" |

## The three parts of a good intent

1. **Outcome:** what should exist or work when it's done. *"A Data Page that returns customer status from the CRM API."*
2. **Constraints:** the rules it must follow. *Application, branch, naming conventions, no hard-coded URLs, thread scope.*
3. **Inputs:** facts the AI can't work out for itself. *Endpoint, auth type, sample JSON, target class.*

If an intent covers all three, the AI rarely needs to ask a question. Menus and forms are a simple way to make sure it does: the form *is* the intent, already structured.

## Why it matters

- **Fewer round-trips:** the AI starts with the full picture.
- **Repeatable results:** the same intent template gives the same shape of output.
- **Easier review:** you check the result against the stated outcome, not against a vague prompt.
- **Lower skill barrier:** people who know the domain can drive the AI without being good at writing prompts.

## Intent vs. spec: are they the same?

They're closely related but not the same. **Spec-driven development** is the more formal, heavier version of the same idea.

| | Intent-driven | Spec-driven |
|---|---|---|
| What you write | A short goal with constraints and inputs | A full spec: requirements, design and tasks |
| Scope | Usually one task or one rule | Usually a whole feature or system |
| The document | Often thrown away once the work is done | Kept with the code as the source of truth |
| Formality | Lightweight and quick | Phased: specify → plan → tasks → implement |

Every spec expresses an intent, but not every intent is a spec. Start with intents for everyday tasks, and move to specs when the work spans a whole feature.

## A quick example

**Prompt-driven:**

> *"Create a decision table to route loan applications."*

The AI then has to ask: which class, which ranges, which outcomes, what's the default?

**Intent-driven:**

```markdown
## Outcome
Route each loan application to the right approval queue based on amount and credit score.

## Constraints
- Branch: LoanRouting
- Return a queue name only; no hard-coded operator IDs
- Every combination must have a result (default: ManualReview)

## Inputs
- Applies-to class: MyCo-Loan-Work-Application
- Columns: .LoanAmount, .CreditScore
- Rules:
  - Amount < 50,000 and score >= 700 -> AutoApprove
  - Amount 50,000-250,000 and score >= 650 -> StandardReview
  - Amount > 250,000 -> SeniorUnderwriter

## Done when
- A 30,000 loan with a 720 score returns AutoApprove
- A 300,000 loan returns SeniorUnderwriter
- Anything unmatched returns ManualReview
```

The AI has what it needs to build the table and test it against your "Done when" checks, with no follow-up questions.

---

## 🧪 Exercise: turn a prompt into an intent (about 30 minutes)

**Goal:** see the difference for yourself on one rule you build often.

**Step 1: Baseline.** Pick a rule type, such as a Data Transform, a When rule or a REST connector. Ask your AI tool for it in one free-text prompt. Count how many follow-up questions it asks and note anything it guessed.

**Step 2: Write an intent template.** Make a Markdown file, for example `intent-when-rule.md`:

```markdown
## Outcome
<What should exist / behave when done>

## Constraints
- Application / access group:
- Branch:
- Naming convention:
- Must not:

## Inputs
- Applies-to class:
- Condition(s):
- Related properties:

## Done when
- <How you'll verify it works>
```

**Step 3: Run it.** Fill in the template and pass the file to your AI tool: *"Execute this intent."* Count the questions again.

**Step 4: Compare.** Look at:

- The number of clarifying questions
- Guesses or defaults you didn't want
- Time to a working rule
- Whether the result met your "Done when" checks

**Stretch goal:** turn the template into a menu or form so the AI collects the inputs before it starts. That's the step from *writing* intents to *capturing* them.

---

**Takeaway:** the AI isn't short of skill. It's short of context. Give it a clear intent and it has much less to ask.
