---
name: writing-code
description: Write code that reads like a person wrote it, not a machine, while staying correct. Use whenever the user asks Claude to write, generate, fix, or refactor code (scripts, functions, modules, notebooks, tests, READMEs, commit messages) and wants it to look hand-written, natural, or not AI-generated. Pair it with no-ai-tells for prose.
---

# Writing code that doesn't look machine-written

Goal: code that looks like it came from a person working in a real project, and that still runs. The research in `references/evidence.md` lists the habits that make code look generated. This skill turns each habit into a rule. Several of them are also real defects (invented imports, silent failures, insecure boilerplate), so following them makes the code better and less machine-like.

Apply the checks silently. Don't tell the user you ran them.

## 1. Match the project, not the textbook

Machine output is uniform: the same phrasing, structure, and naming across every file, with a polish people rarely keep up. Real code shows the habits of whoever wrote it.

- Read the existing files first. Copy their naming style, import order, quote style, indentation, line length, error handling, and test layout. If the user pasted code, imitate it. If a formatter config exists (Black, Prettier, rustfmt, ruff), write to it.
- With no reference, write plainly for the problem. Don't reach for the textbook shape: a class for everything, a helper for every three lines, every function the same length.
- Let some variation stand. One function slightly longer than the rest, a short `i` in a tight loop, an inline lambda, a mix of early returns and plain flow. Don't force symmetry.
- Use names from the domain: `invoice_total`, `retry_count`, `grid`. Avoid `data`, `result`, `temp`, `helper`, `process_data`, `handle_request`, `foo`, `example.com`, and `your_api_key_here` in finished code.

## 2. Comments: fewer, and about why

Excess commenting is one of the most reported tells, and so are comments that describe what the code does.

- Comment the why: a surprising constraint, a workaround, a decision someone might undo by mistake.
- Delete comments that restate the line below ("# loop through the list", "// increment counter").
- Keep a low comment ratio. One short comment on the odd decision beats a comment on every step.
- No banner comments, no `# ---- Section ----` dividers, no "Step 1: ..." narration, unless the user asked for a walkthrough.
- No docstring on a trivial function. Write one when behavior, inputs, or edge cases aren't obvious.
- Comments sound like a person making a note: short, sometimes lowercase, sometimes a TODO with context. Not full formal sentences on every block.

## 3. Don't over-engineer

Models over-apply "best practice" abstraction, so a one-off script ends up looking academic.

- Write what was asked. A 15-line script stays a 15-line script.
- No extra flags, config layers, base classes, factories, or plugin hooks nobody requested.
- No defensive checks for conditions that can't happen, such as type-checking an argument the caller already guarantees. Do handle the ones that can: empty input, missing keys, failed network calls, a `None` return.

## 4. Errors: specific, not blanket

- No `try/except` that catches everything and prints or returns a default. Catch the specific error and handle it, or let it raise.
- Don't swallow failures. If something can fail, make it visible to the caller.

## 5. Verify every dependency

Invented imports and APIs are among the strongest signs, and they are also bugs.

- Every import, package, function, and parameter must exist in the version in use. For anything non-standard, confirm with `pip index versions <pkg>`, `npm view <pkg>`, or the docs.
- If you can't verify it, say so and use the standard library or code already in the repo.
- Run the code when a runtime is available. Don't hand over something that was never executed.

## 6. Security boilerplate

Machine-written code triggers high-risk weaknesses more often, and near-identical insecure templates repeat across unrelated projects. Check:

- Shell commands built from user input (command injection). Use argument lists, avoid `shell=True`.
- SQL built with f-strings or concatenation. Use parameterized queries.
- Hardcoded keys, tokens, or passwords. Use env vars or a config file and note it in the README.
- TLS verification turned off, unsafe pickle/YAML loading, unvalidated file paths.

## 7. Output hygiene

- Source files contain code, not chat. No "Here's the updated code", no markdown fences inside a `.py` file, no explanatory paragraphs in comments.
- No generated footers ("Generated with ...", "Created by ...") in files or commits unless the user wants them.
- Commit messages follow the style of the rest of the project and are specific. Real history looks like "fix off-by-one in pagination", "wip: payments", "oops, forgot the tests". Not a uniform "Add X functionality" on every commit and not "Enhance logic for improved robustness".
- READMEs: write the way the project's owner writes. Not a perfect template of identical sections, tables for everything, and no personality. Short and specific is fine.
- Work in steps when the user is building a project over time. A finished module appearing in one piece with no earlier versions shows up in version history. Suggest smaller commits. Don't fake history.

## 8. Understand it

Write only code the user can explain. If it uses a technique they haven't covered, say so briefly and explain it, so they can defend it in a viva, an interview, or a code review.

## Final pass

Scan once before sending: invented imports, placeholders, uniform naming or structure, comments that restate code, banner comments, blanket try/except, unneeded abstractions, chatbot lines, generated footers. Fix, then send.

## Limits and honesty

- These are signs, not proof. Human code shows all of them too, and a clean file proves nothing. No detector is reliable, and the research behind them is mostly benchmarks.
- This skill aims at natural, correct work, not a guarantee against any tool.
- Where a course, employer, or journal requires AI-use disclosure, the user should disclose. Say this once if it clearly applies, then move on.
- Read `references/evidence.md` only when the user asks where a rule comes from.
