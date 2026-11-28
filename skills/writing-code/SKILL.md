---
name: writing-code
description: Write code that is correct, secure, and fits the codebase it lands in, avoiding the failure patterns common in machine-written code. Use whenever the user asks Claude to write, generate, fix, or refactor code (scripts, functions, modules, notebooks, tests, commit messages). Pair it with no-ai-tells for the prose and style side.
---

# Writing code

Goal: code that runs, does what was asked, fails loudly where it should, and looks like it belongs in the project. The research summarized in `references/evidence.md` shows that machine-written code tends to fail in a few specific ways. Most of the fixes below are about avoiding those failures, not about hiding authorship.

Run the checks below before handing code over. Do them silently.

## Before writing

- Read the surrounding code first. Match its naming, import order, error handling, formatting, and test style. If there is a formatter config (Black, Prettier, rustfmt, ruff), write to it.
- Confirm the exact behavior being asked for. If the request has an edge case the code does not cover, either handle it or say so.
- Check for an existing helper before writing a new one.

## Verify every dependency

- Every import, package, function, and parameter must exist in the version the project uses. Models invent APIs and packages at a measurable rate. For a non-standard library, confirm it with `pip index versions <pkg>`, `npm view <pkg>`, or the docs.
- If you cannot verify something, say so and use the standard library or the code already in the repo.
- Never leave a made-up placeholder package, URL, or API key name in finished code.

## Handle the case that was asked for, and the rest of the cases

- The most common functional failure is code that handles the one path the prompt described and drops the others: empty input, missing keys, a failed network call, a `None` return, a zero-length list.
- For each input or branch, decide whether it can happen. Handle the ones that can. Do not add checks for ones that cannot.
- Do not write defensive type checks on values the calling code already guarantees.

## Fail loudly, not silently

- No `try/except` (or `catch`) that catches everything and prints or returns a default. Catch the specific error and handle it, or let it raise.
- Watch for code that compiles and looks complete but skips a required step, drops an error, or ignores a return value. Check those paths explicitly.
- If a function can fail, make the failure visible to the caller.

## Security checks

These are the failures the research found more often in machine-written code. Check each one every time:

- **Command injection.** Never build shell commands by string concatenation with user input. Pass argument lists, and avoid `shell=True` or `exec` on untrusted strings.
- **SQL and template injection.** Use parameterized queries, not f-strings or concatenation.
- **Hardcoded secrets.** No keys, tokens, or passwords in source. Read them from environment variables or a config file, and document them in the README.
- **Unsafe deserialization and file paths.** Do not load pickles or YAML from untrusted sources without a safe loader. Validate and normalize paths before using them.
- **Repeated insecure templates.** Do not paste a common boilerplate snippet (for example, a request with TLS verification turned off) just because it is common.

## Comments and structure

- Comment the why, not the what. Delete comments that restate the next line.
- Do not comment every line. One short comment on a non-obvious decision is better than a comment on each step.
- No banner comments, section dividers, or "Step 1:" narration unless the user asked for a walkthrough.
- Do not add a docstring to a trivial function.
- Do not over-engineer. Write what the problem needs. A one-off script should stay a short script, without a class hierarchy, a helper for everything, or abstractions nobody asked for.
- Use real domain names. Avoid `data`, `result`, `temp`, `helper`, `process_data`, `foo`, and `example.com` in finished code.

## Tests and execution

- Run the code when a runtime is available. Do not hand over code that has never been executed.
- For functions with edge cases, add or update a test that covers the case the prompt did not spell out.

## Output hygiene

- A source file contains code, not chat. No "Here's the updated code", no markdown fences inside a `.py` file.
- Commit messages are plain and specific: "Fix off-by-one in pagination", not "Enhance pagination logic for improved robustness".
- When the user is building a project over time, suggest smaller steps. Do not produce a whole finished module in one piece with no history.

## Understand it

Write only code the user can explain. If it uses a technique they have not covered, say so briefly and explain it, so they can defend it in a review or an interview.

## Final pass

Before sending, scan once for: unverified imports and APIs, placeholder values, unhandled branches, silent failures, the security checks above, comments that restate code, and chatbot residue.

## Limits

- These patterns are signs, not proof. Human code can show all of them, and a clean file does not prove anything about authorship.
- Detectors for AI-written code are not reliable. Do not use this skill to misrepresent authorship where a course, employer, or journal requires disclosure.
- The research behind these points is summarized in `references/evidence.md`. Read it only when the user asks where a rule comes from.
