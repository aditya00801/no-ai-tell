# Evidence behind the rules

Source report: "Signs of AI-Written Content and Code: Research Report" (26 Nov 2026). Rule numbers refer to SKILL.md.

## Text

- Wikipedia, "Signs of AI writing" (WikiProject AI Cleanup): https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
  Basis for text rules 1 to 5, 9 to 12: importance inflation, promotional tone, editorial commentary, stock connectors, section-ending summaries, em dashes, formatting habits, chatbot residue, fake citations. The page says it lists signs of a problem, not proof.
- Kobak, Gonzalez-Marquez, Horvat, Lause. "Delving into ChatGPT usage in academic writing through excess vocabulary." arXiv 2406.07016.
  Basis for rule 6. 14 million PubMed abstracts, 2010 to 2024. "Delves" about 28x expected, "underscores" about 10.9x, "showcasing" about 10.2x. Population-level evidence only.
- Kobak et al. follow-up on full-text biomedical papers, arXiv 2608.10715: excess LLM-associated vocabulary in 89% of papers by end of 2025.
- Liang, Yuksekgonul, Mao, Wu, Zou. "GPT detectors are biased against non-native English writers." arXiv 2304.02819 (Patterns, 2023).
  Basis for the "no detector is reliable" limit and the point that even rhythm and low perplexity are weak signals. 61.22% of non-native TOEFL essays flagged as AI by seven detectors.
- OpenAI, "New AI classifier for indicating AI-written text": https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/
  26% true positive rate, 9% false positive rate, withdrawn 20 July 2023 for low accuracy; unreliable on code.

## Code

- Shi et al. "Between Lines of Code: Unraveling the Distinct Patterns of Machine and Human Programmers." arXiv 2401.06461. Machine code is more concise, narrower in tokens, follows common paradigms; gap is clearest in whitespace and newline tokens.
- Park, Jin, Cha, Han. "Detection of LLM-Paraphrased Code and Identification of the Responsible LLM Using Coding Style Features." arXiv 2502.17749. Differences in naming consistency, structure, readability; comment ratio was the biggest single difference.
- "Automatic Detection of LLM-Generated Code: A Comparative Case Study..." arXiv 2409.01382. Structural and stylometric features differ significantly; granularity (function vs class) matters about 8.6x more than model choice.
- "ChatGPT Code Detection: Techniques for Uncovering the Source of Code." arXiv 2405.15512.
- Spracklen et al. "We Have a Package for You!" USENIX Security 2025, arXiv 2406.10279. 576,000 samples, 16 models; at least 5.2% hallucinated packages for commercial models and 21.7% for open-source; 205,474 unique fake names. Basis for "verify every import".

## Not from a study

The code heuristics about swallowed errors, placeholders, redundant comments, and file-appears-at-once commit history are reviewer experience, not tested findings. They are included because they also cause bugs or review friction.
