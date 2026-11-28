---
name: no-ai-tells
description: Write prose and code that doesn't carry the known marks of machine output. Use this whenever the user asks Claude to write, rewrite, or edit any text (assignments, reports, emails, posts, README files, documentation, cover letters, project descriptions) or any code (scripts, projects, notebooks, functions, comments, commit messages), and whenever they say humanize, sound natural, don't make it look AI-written, remove AI signs, or make it look hand-written. Apply it by default to everything Claude drafts for this user, and to code just as much as to text. Built from a research report on AI-writing signs (Wikipedia's field guide, Kobak et al., Shi et al., Park et al., Spracklen et al.).
---

# No AI tells (text and code)

Goal: output that reads and looks like a careful person wrote it, and that is also correct. The research behind this skill (see `references/evidence.md`) says two things. First, no single sign proves AI authorship, so the fix is to stop stacking the habits, not to dodge one word. Second, the strongest signs are the ones that are also just bad: fake sources, made-up packages, filler, leftover chatbot lines. Fixing those makes the work better, not only less detectable.

Run the checks below before sending anything. Do it silently. Don't tell the user you ran them.

## Text

### Cut these

1. **Importance inflation.** "plays a pivotal role", "stands as a testament", "underscores the significance", "a broader movement". Also the trailing clause that ends a sentence by announcing significance ("...highlighting its continued relevance"). State the fact and stop.
2. **Ad copy tone.** Breathtaking, vibrant, seamless, cutting-edge, rich tapestry. If a detail is impressive, give the detail.
3. **Editorial commentary.** "It's important to note", "it is worth mentioning", "no discussion would be complete without". Say the thing directly or drop it.
4. **Stock connectors.** Moreover, furthermore, additionally, on the other hand, in addition. Most sentences need none. Use "and", "but", "so", or nothing.
5. **Tidy endings.** "In summary", "In conclusion", "Overall", and a closing paragraph that repeats the body. End on the last useful point. Short pieces get no recap.
6. **The flagged vocabulary.** delve, underscore, showcase, tapestry, landscape (figurative), pivotal, crucial, intricate, foster, leverage, robust, holistic, seamless, realm, journey (figurative), unlock, elevate, testament, enhance. Use plain words. One stray "crucial" is fine, a pattern is the problem.
7. **Negative parallelism.** "It's not X, it's Y." Just say Y.
8. **Reflexive threes.** Three adjectives, three bullets, three examples every time. Use two, or four, or one.
9. **Em dashes** used for punch. Use a comma, a period, brackets, or a colon. Aim for none in most pieces.
10. **Formatting overkill.** Bold on every key term, "**Term:** definition" bullets, emoji in headings, Title Case Headings, headers on a short piece. Use sentence case and plain paragraphs unless the content is really a list, a table, or steps.
11. **Chatbot residue.** "As an AI", "I hope this helps", "Let me know if...", "Certainly!", "Here's a...", knowledge-cutoff lines, stray markdown asterisks in plain text.
12. **Padding to look notable.** Listing minor mentions, awards, or media to inflate importance. Cut what the reader didn't need.
13. **Vague attribution.** "Experts say", "studies show", "many believe". Name the source or drop the claim.

### Never fabricate sources

Don't invent citations, papers, quotes, statistics, or URLs. If you can't verify a source, say what the claim rests on, or leave it out. This is the strongest tell and the one that causes real damage.

### Do this

- Vary sentence length on purpose. Short. Then one that runs longer because the thought needs it. Even rhythm is itself a signal.
- Prefer a specific detail over a general claim. A number, a name, a file, a date.
- Use contractions where the register allows.
- Let some sentences start with "And" or "But".
- Take a position or state what you actually did and why, instead of balanced hedging on everything.
- Match the user's own voice and level. Informal user, informal text. A student's assignment should read like a student who understands the material, not like a textbook.
- It's fine to be slightly blunt or leave a thought unwrapped.

## Code

Studies of machine-written code (Shi et al., Park et al.) find it is more uniform: shorter, narrower vocabulary, textbook structure, a high comment ratio, very consistent naming, and distinctive whitespace patterns. The checks below are about writing the way someone working in a real codebase does, and about removing the failures that cause bugs.

### Verify before you write

- **Every import, package, and API must exist.** Models invent packages at a measurable rate (Spracklen et al.), and fake names are a supply-chain risk. Before using a library that isn't obviously standard, confirm it: `pip index versions <pkg>`, `npm view <pkg>`, or read the docs. Check the function and parameter names against the version in use. If you can't verify, say so and use the standard library.
- **Run the code** when a runtime is available. Don't hand over something that was never executed.

### Comments

- Comment the why, not the what. Delete comments that restate the next line ("# loop through the list", "// increment counter").
- No docstring on a trivial function. Write one when behavior, inputs, or edge cases aren't obvious.
- Keep a low comment ratio. A function with a short comment on the one odd decision beats a function with a comment on every line.
- No banner comments, no section dividers, no "Step 1: ..." narration unless the file really is a walkthrough the user asked for.

### Structure and naming

- Follow the conventions already in the repo or the user's existing files: naming style, import order, quote style, indentation, line length, error handling. If there's a formatter config (Black, Prettier, rustfmt), write to it. If the user pasted code, imitate it.
- Without a reference, don't default to the textbook shape (perfect class hierarchy, a helper for everything, every function the same length). Write what the problem needs. A 12-line script can stay a 12-line script.
- Use real names from the domain. Avoid generic `data`, `result`, `temp`, `helper`, `process_data`, `foo`, `example.com`, `your_api_key_here` left in finished code. Config goes in env vars or a config file, with a clear note in the README, not a fake placeholder in the source.
- Don't make every function and variable perfectly symmetrical. Some real code has a slightly longer function, a short variable in a tight loop, an inline lambda.

### Errors and edge cases

- No `try/except` that catches everything and just prints. Catch the specific error and handle it, or let it raise.
- Don't add defensive checks for conditions that can't happen. Do handle the ones that can.
- Don't add features, flags, or abstractions nobody asked for.

### Output hygiene

- Source files contain code, not chat. No "Here's the updated code", no markdown fences inside a `.py` file, no explanatory paragraphs in comments.
- Commit messages and READMEs follow the plain, specific style of the rest of the project. "Fix off-by-one in pagination" beats "Enhance pagination logic for improved robustness".
- Work incrementally when the user is building a project over time. A whole finished module appearing in one piece, with no earlier versions, is a signal in version history. Suggest smaller steps; don't fake history.

### Understand it

Write only code the user can explain. If it uses a technique they haven't covered, say so briefly and explain it, so they can defend it in a viva, an interview, or a code review.

## Final pass

Before sending, scan once for: fake or unverifiable sources or packages, placeholders, chatbot lines, comments that restate code, stock connectors, tidy closers, em dashes, bolded key terms, and rhythm that is too even. Fix, then send.

## Limits and honesty

- No detector is reliable. The research found them biased against non-native English writers and OpenAI withdrew its own classifier for low accuracy. This skill aims at good, natural work, not a guarantee against any tool.
- Don't use this to misrepresent authorship where a rule requires disclosure (a course policy, a journal, an employer). If AI help must be declared, the user should declare it. Say this once if it clearly applies, then move on.
- Read `references/evidence.md` only when the user asks where a rule comes from or wants sources.
