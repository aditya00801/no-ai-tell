AI-written code has no single reliable signature. Most of the evidence is a set of patterns that make code look machine-generated, plus some research on how well automated detectors work.

**Style and structure tells**
- **Over-commenting.** OX Security's report on AI-generated code lists "comments everywhere" as one of 10 anti-patterns, describing excessive inline comments beyond normal human practice. Practitioners note that comments tend to explain *what* the code does instead of *why*. [OX Security](https://www.ox.security/wp-content/uploads/2025/10/Army-of-Juniors-The-AI-Code-Security-Crisis.pdf)
- **Defensive checks for impossible cases.** Code often validates inputs that can't occur in context, such as type-checking a value the calling code already guarantees. [Medium/LevelUp](https://levelup.gitconnected.com/9-dead-giveaways-that-ai-wrote-this-code-a9fee49fff78)
- **Over-engineering.** Models trained on "best practice" examples tend to over-apply abstraction and reusability, so a one-off script ends up looking academic. [DEV Community](https://dev.to/unknown_destroyer_f353870/why-ai-generated-code-feels-weird-1bd2)
- **Uniformity across files.** The same tool's output often shows repeated phrasing, structure, and variable naming, with a polish humans rarely keep up consistently. [DEV Community](https://dev.to/unknown_destroyer_f353870/why-ai-generated-code-feels-weird-1bd2)
- **Code is longer and more uniform.** In one SemEval-2026 dataset, AI code was longer and more uniform in length than human code, though this reversed for C++ and Java. [arXiv 2605.01596](https://arxiv.org/pdf/2605.01596)

**Functional tells (plausible-looking but wrong)**
- Hallucinated imports and APIs, which research lists as a distinct failure mode. [arXiv 2508.21634](https://arxiv.org/pdf/2508.21634)
- Handling only the case the prompt described and dropping the rest. [DEV Community](https://dev.to/radpdx/14-patterns-ai-code-generators-get-wrong-and-how-to-catch-them-45l9)
- Code that compiles and looks complete but fails silently at runtime or skips the behavioral contracts of the codebase. [DEV Community](https://dev.to/radpdx/14-patterns-ai-code-generators-get-wrong-and-how-to-catch-them-45l9)

**Security tells**
- AI code more frequently triggers high-risk weaknesses, including command injection and hardcoded secrets. [arXiv 2508.21634](https://arxiv.org/pdf/2508.21634)
- Near-identical insecure templates recur across unrelated projects, which the authors attribute to shared models. [arXiv 2512.18567](https://arxiv.org/pdf/2512.18567)

**Repository and metadata tells**
- Generic commit messages like "Add user authentication with JWT tokens" repeated across commits, compared with human-style messages like "fix typo in readme". [DEV Community / detecting-ai-code skill](https://skills.sh/galihcitta/dotclaudeskills/detecting-ai-code)
- Generated footers such as "Generated with Claude Code" or config files like CLAUDE.md or .cursorrules. [detecting-ai-code skill](https://skills.sh/galihcitta/dotclaudeskills/detecting-ai-code)
- Research on fingerprinting found tool-specific commit and code-structure patterns, for example, distinctive multiline commit patterns for Codex. [arXiv 2601.17406](https://arxiv.org/pdf/2601.17406)

**How reliable is automatic detection?**
- Results vary a lot. A January 2026 study reports very high scores (ROC-AUC 0.995) for feature-based detectors on a 600k-sample benchmark. [arXiv 2601.19264](https://arxiv.org/abs/2601.19264v1)
- Earlier work was much weaker. One study found that a classifier based on CodeBERT was not necessarily good at telling human and ChatGPT code apart. [arXiv 2307.09381](https://arxiv.org/pdf/2307.09381)
- Detectors trained on one model often fail to generalize to others. [arXiv 2409.01382](https://arxiv.org/html/2409.01382v2)

**Caveats**
- Most of these signs describe code that hasn't been reviewed closely, not code that was AI-assisted. Human code can show all of them too.
- The practitioner blogs are informal, and some are promotional for tools. The research papers are more reliable, but they are mostly benchmarks, so real-world accuracy is harder to pin down.
- For code review, checking for the functional and security issues (hallucinated APIs, silent failures, injection risks) matters more than trying to prove where the code came from.

If you want, I can dig into one area, such as a checklist for reviewing code for these patterns or the security-focused research.