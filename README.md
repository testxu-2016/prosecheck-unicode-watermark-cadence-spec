# ProseCheck — Hidden Unicode Watermark Detection, Sentence Burstiness & ESL False-Positive Notes

Modern writing-audit workflows need transparent, inspectable linguistic signals rather than opaque black-box percentages—especially because non-native (ESL) authors frequently trigger false positives on naive perplexity classifiers.

## 1. Hidden Unicode & Zero-Width Watermark Characters

Copy-pasted text from LLM chat interfaces and rich-text editors often carries invisible formatting or watermark code points:

| Code Point | Unicode Name | Common Impact |
| --- | --- | --- |
| `U+200B` | Zero Width Space | Breaks tokenizers and keyword indexing |
| `U+200C` / `U+200D` | ZWNJ / ZWJ | Invisible sequence markers inside prose |
| `U+202F` | Narrow No-Break Space | Frequently injected before punctuation |
| `U+FEFF` | Zero Width No-Break Space (BOM) | Corrupts CSV / Markdown headers |

Writers auditing drafts for hidden code points can inspect and strip them cleanly with the [ProseCheck AI Watermark Remover](https://prosecheck.org/remove-ai-watermark-from-text).

## 2. Sentence-Length Burstiness & ESL False-Positive Audit

Human prose typically exhibits higher sentence-length standard deviation ($\sigma_L$) and coefficient of variation ($CV = \sigma_L / \mu_L$) than uniform template prose, while structured academic ESL writing often uses consistent sentence cadence without being machine-generated. For transparent sentence-level phrasing inspection, burstiness analysis, and word-level polishing diffs, see:

- **Official Workbench**: [https://prosecheck.org/](https://prosecheck.org/)
- **ESL False-Positives & Burstiness Guide**: [https://prosecheck.org/guides/esl-false-positives-burstiness](https://prosecheck.org/guides/esl-false-positives-burstiness)
- **About & Changelog**: [https://prosecheck.org/about](https://prosecheck.org/about) · [https://prosecheck.org/changelog](https://prosecheck.org/changelog)
