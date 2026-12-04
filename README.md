# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### How the analyst learns

```mermaid
flowchart TD
    A[Starting instructions] --> B[Score on check to set the baseline]
    B --> C[Analyst answers learn questions]
    C --> D[Group errors by wording and sample up to three per group]
    D --> E[Creative model proposes a complete instruction sheet]
    E --> F[Analyst tries the proposal on check]
    F --> G{Higher accuracy?}
    G -->|Yes| H[Keep proposal]
    G -->|No| I[Keep previous best]
    H --> J{Stop?}
    I --> J
    J -->|Continue| C
    J -->|Finish| K[Use best instructions on unseen test questions]
```

The analyst makes one call per question. It asks for an arithmetic expression and a numeric answer, evaluates the expression with the supplied calculator, and uses the numeric answer if the expression cannot be evaluated. After scoring the starting instructions on the check set, the loop groups learning errors by question wording and shuffles them with a round-specific seed. The optimizer sees up to three examples per group, including the report, prediction and target. Its job is to infer the calculation that would explain the targets and preserve rules that already work. A rewrite must beat the best check accuracy to replace it. Two consecutive unsuccessful proposals end the search. It also stops at a perfect check score, when there are no learning errors, before a round would exceed the call budget, or after five rounds.

### Public desk results

```mermaid
xychart-beta
    title "Public check accuracy"
    x-axis ["Initial", "Round 1", "Round 2"]
    y-axis "Correct (%)" 0 --> 100
    bar [55, 97, 99]
```

The baseline answered 55 of 100 check questions correctly. The first rewrite reached 97 and the second reached 99, so both were kept. The next pass found no learning errors and produced no further candidate. The retained instructions answered **98 of 100 public test questions correctly**. Learning used 542 model calls. The complete run took 4.3 minutes. See the [round history](history.csv) and [test predictions](results.csv).

### What the optimizer learned

The [final instruction sheet](best_instructions.txt) distinguishes phrases that sound similar in conversation. For Harbour, "change in X" calls for a signed percentage relative to the starting value. "By how much did X decrease" asks for the size of the decline in the original units. The optimizer chose compound annual growth for multi-year growth and a percentage-point difference for changes in share. It also directed the analyst to carry full precision through the calculation. Ordinary averages and ratios received no dedicated formula.

Rule 3 gives a complete percentage-change formula. Rule 7 describes signed change as "later minus earlier" without repeating the denominator. That works as a reminder about the sign but is incomplete as a calculation. Both missed test answers equal the raw difference. The pattern is consistent with that ambiguity, although the results record only the final numbers and cannot establish which rule the model followed.

### One remaining mistake

In T059, assumed exercise of stock options went from 0.3 million shares in 2018 to 0.6 million in 2019. The analyst returned 0.3, exactly the increase in millions of shares. Harbour expected 100 because the amount doubled: (0.6 - 0.3) / 0.3 x 100 = 100%. A calculator can evaluate either expression correctly. The mistake here is choosing which quantity to report.

## Reflection

My first rule for working with an AI analyst is to agree on the question before asking for a number. If I ask a colleague how much sales changed, I might have dollars in mind while she is thinking in percentages. Both of us can do the arithmetic correctly and still walk away with different answers. When the distinction matters, I would like the analyst to show me its calculation in one line. I can usually spot a disagreement about units faster there than in a polished paragraph.

I would also keep a few examples aside whenever I ask an agent to improve its work. A revised instruction can explain the mistake sitting in front of me and quietly spoil an answer that used to be right. Trying it on another set gives me a reason to accept a change. I would still read individual cases, especially when a decision turns on a single number. An average score cannot tell a colleague whether the figure in her presentation uses the right year.

The part I want to keep doing myself is deciding what the answer will be used for. An agent can learn that a desk prefers a particular convention, but someone still has to decide whether that convention answers the client's question. Before passing a figure along, I would open the table and try to explain the denominator aloud. If I cannot do that, I have a concrete question to take back to the analyst.
