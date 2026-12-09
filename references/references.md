# References — A22 Testing and Evaluating AI Applications

This file lists only the sources that are actually named in the presentation slides or speaker notes of
`presentation/A22_AI_Testing_Presentation_FINAL.pptx`. Nothing has been added from outside the deck.

## Important note on completeness

The final slide of the presentation ("References and Further Reading") states:

> "Primary sources cited throughout. Full URLs and access dates are in References_FINAL.md."

That separate `References_FINAL.md` file was **not** supplied with the presentation, and it is **not** part of
this repository. Consequently:

- no URLs are given below, because the presentation does not contain them;
- no access dates are given, because none are available;
- bibliographic details that the deck does not state (full author lists, exact titles, venues, page numbers,
  DOIs, publisher locations) are marked as **[not stated in the presentation]** rather than reconstructed.

Where a detail can be supplied later, it should be taken from the team's own `References_FINAL.md`, not guessed.

## Sources cited in the presentation

### Governance, standards and evaluation practice

1. **NIST — Artificial Intelligence Risk Management Framework (AI RMF 1.0), AI 100-1, January 2023.**
   Publisher: US National Institute of Standards and Technology.
   Cited for: trustworthy AI characteristics (slides 4, 17) and the Govern / Map / Measure / Manage functions
   (slides 19, 27). Full title, DOI and URL: **[not stated in the presentation]**.

2. **OWASP — Top 10 for Large Language Model Applications, 2023/24 and 2025 editions.**
   Publisher: OWASP GenAI Security Project.
   Cited for: LLM01 Prompt Injection (both editions), LLM02 Insecure Output Handling (2023) and
   LLM05:2025 Improper Output Handling (slide 16). Exact document titles per edition and URLs:
   **[not stated in the presentation]**.

3. **Anthropic — "Challenges in evaluating AI systems", October 2023.**
   Cited for: eval saturation and formatting sensitivity (~5% shift in MMLU scores), cost and variability of
   human evaluation, non-determinism and imperfect proxies (slides 12, 13, 22, 25).
   Publication venue (blog post / essay) and URL: **[not stated in the presentation]**.

4. **scikit-learn — documentation on metrics and common pitfalls.**
   Cited for: definitions of accuracy, precision, recall and F1 (slide 10), and for splitting data before
   preprocessing to avoid leakage (slides 6, 8). Exact page titles, documentation version and URL:
   **[not stated in the presentation]**.

5. **Google — Machine Learning Crash Course, modules on dividing datasets and evaluation.**
   Cited for: train / validation / test splitting, and for the warning that test sets wear out with repeated
   use (slides 6, 8). Module titles and URL: **[not stated in the presentation]**.

### Metrics and evaluation methods

6. **Papineni et al. (2002) — BLEU.**
   Cited for: n-gram overlap metric for machine translation (slides 14, 29). Venue stated as ACL.
   Full author list, exact title and pages: **[not stated in the presentation]**.

7. **Lin (2004) — ROUGE.**
   Cited for: n-gram overlap metric for summarisation, comparing system output against reference summaries
   (slides 14, 29). Venue stated as ACL. Initial(s), exact title and pages:
   **[not stated in the presentation]**.

8. **Zheng et al. (2023) — "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena".**
   Venue stated as NeurIPS 2023. Cited for: LLM-as-a-Judge methodology, agreement with human preferences,
   and position / verbosity / self-enhancement biases (slides 21, 23). Full author list and URL:
   **[not stated in the presentation]**.

### Benchmarks and datasets

9. **Hendrycks et al. (2021) — MMLU.**
   Cited for: 57 tasks covering broad knowledge and reasoning (slides 21, 29). Exact title and URL:
   **[not stated in the presentation]**.

10. **Lin et al. (2021) — TruthfulQA.**
    Cited for: 817 questions measuring truthfulness rather than fluency (slides 15, 21, 29).
    Exact title and URL: **[not stated in the presentation]**.

11. **Chen et al. (2021) — HumanEval.**
    Cited for: 164 Python problems and the pass@k metric for code generation (slides 21, 29).
    Exact title and URL: **[not stated in the presentation]**.

12. **Zellers et al. (2019) — HellaSwag.**
    Cited for: commonsense sentence completion; humans above 95%, contemporary models below 48%
    (slides 21, 29). Exact title and URL: **[not stated in the presentation]**.

13. **Cobbe et al. (2021) — GSM8K.**
    Listed as a benchmark on the references slide (slide 29); no further details are given in the deck.
    Exact title, dataset description and URL: **[not stated in the presentation]**.

14. **Liang et al. (2022) — HELM.**
    Attributed to Stanford CRFM (Center for Research on Foundation Models). Cited for: holistic, multi-metric,
    multi-scenario evaluation (slides 21, 29). Exact title and URL: **[not stated in the presentation]**.

### Robustness and adversarial examples

15. **Szegedy et al. (2013) — adversarial examples.**
    Cited for: imperceptible perturbations that cause misclassification, and the transfer of adversarial
    examples across architectures (slide 18). The paper title is **not stated in the presentation**, so it is
    not supplied here. Venue and URL: **[not stated in the presentation]**.

16. **Goodfellow, Shlens & Szegedy (2014) — "Explaining and Harnessing Adversarial Examples".**
    Cited for: the linear explanation of adversarial vulnerability and the Fast Gradient Sign Method (FGSM)
    (slide 18). Venue and URL: **[not stated in the presentation]**.

### Textbooks

17. **Goodfellow, Bengio & Courville (2016) — Deep Learning.**
    Listed as a foundational reference (slide 29). Publisher and URL: **[not stated in the presentation]**.

## Tools named in the presentation (not bibliographic sources)

Slide 20 names MLflow, Evidently AI, Weights & Biases, Great Expectations, OpenAI Evals, DeepEval, Ragas,
Promptfoo, LangSmith, Giskard, pytest, JUnit and Selenium. These are products and frameworks, not cited
publications, and the speaker notes explicitly describe their capability claims as vendor claims rather than
independent benchmarks. They are therefore not listed as references here.

## Verification notes

- All 29 slides and all 29 speaker-note pages were inspected to compile this list; the sources above are the
  ones named in the deck.
- The speaker-note pages carry a recurring header reading `1.7.2013`. This appears to be an artifact of the
  template used to build the notes and is **not** an access date or a citation date; it is therefore not
  reproduced as bibliographic information.
- Slide 11 (worked confusion matrix) and slide 7 (input-handling example) are explicitly labelled in the
  speaker notes as illustrative, constructed examples, not published experimental results, so no source is
  attributed to their numbers.
