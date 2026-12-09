# A22 — Testing and Evaluating AI Applications

**Presentation title:** Testing & Evaluating AI Applications — Methods, metrics, challenges and practical approaches
**Topic:** A22 — Testing and Evaluating AI Applications
**Track:** Basic Track (Grade 3.0)

## University assignment

| Item | Details |
| --- | --- |
| University | Vistula University |
| Assignment | Team Project (IT course) |
| Topic code | A22 — Testing and Evaluating AI Applications |
| Track | Basic Track (Grade 3.0) |
| Deliverables | Presentation (29 slides, with speaker notes) and a recorded presentation |
| Recording requirement | Minimum 40 minutes |

## Authors

| Author | Student ID |
| --- | --- |
| Muhammadjon Negmatov | 68899 |
| Imam Hossain | 73947 |

Team GitHub profile: [vistula-team-project-73947](https://github.com/vistula-team-project-73947)

## Project description

This team project explains why AI applications need their own testing discipline and how such testing is actually carried out. Because the behaviour of an AI system is learned from data rather than written as explicit rules, it cannot be verified by reading source code — quality has to be measured on held-out data with metrics, benchmarks and structured evaluation.

The presentation moves from the fundamentals (testing lifecycle, functional testing, data quality, classification metrics and a worked confusion matrix) through the specifics of large language models (hallucination, prompt injection, bias, robustness, safety) to practical tooling (evaluation frameworks, benchmarks, human vs automated evaluation, LLM-as-a-Judge) and ends with a six-step testing workflow, common challenges, best practices and future directions. Every technical claim is tied to a primary or authoritative source, and illustrative examples are labelled as such in the slides and speaker notes.

## Individual contributions

The repository and the presentation are the result of collaborative work by both authors. The exact division of work is not documented in the available materials, so no per-person breakdown is claimed here: both authors contributed to the research, the slide content and speaker notes, and the recorded presentation. Any future, more detailed attribution should be based on the team's own records rather than on assumptions.

## Presentation contents

The deck contains 29 slides, each with speaker notes.

**Part I — Introduction (slides 1–5)**
1. Title slide — topic, authors, student IDs
2. Presentation overview and roadmap
3. What are AI applications? — learned mappings, data dependence, system context
4. Why testing AI applications matters — non-determinism, implicit behaviour, drift, safety
5. Traditional vs AI testing — asserting outputs vs measuring distributions

**Part II — Fundamentals (slides 6–12)**
6. The AI application testing lifecycle — data, model, prompt/integration, production
7. Functional testing of AI applications — workflow, edge cases, integration contracts
8. Data quality and dataset testing — leakage, class imbalance, label quality, representativeness
9. Model performance evaluation — hold-out sets, task-appropriate metrics, fair comparison, calibration
10. Understanding classification metrics — accuracy, precision, recall, F1, confusion matrix, ROC-AUC
11. Confusion matrix explained — a worked spam-classifier example
12. Regression testing in AI systems — prompt/model changes, non-determinism, eval saturation

**Part III — Modern AI and LLMs (slides 13–19)**
13. Testing large language models — factuality, hallucination, prompt safety, bias, robustness, alignment
14. Evaluating AI-generated responses — BLEU/ROUGE, groundedness, human judgement, LLM-as-a-Judge
15. Hallucinations and factual accuracy — accept/reject/ask, grounding, truthfulness benchmarks
16. Prompt testing and prompt injection — OWASP LLM01 and LLM05:2025, attack surface, defences
17. Bias, fairness and ethical considerations — sources of bias, disaggregated metrics, NIST AI RMF
18. Robustness and adversarial testing — adversarial examples, FGSM, LLM robustness, red-teaming
19. Safety and security testing — safety vs security testing, governance, continuous evaluation

**Part IV — Tools and practice (slides 20–24)**
20. Popular AI testing and evaluation tools — ML lifecycle, LLM evaluation, classical testing, benchmarks, security
21. Benchmarking AI models — MMLU, TruthfulQA, HumanEval, HellaSwag, HELM, MT-Bench / Chatbot Arena
22. Human evaluation vs automated evaluation — strengths and limits of each
23. LLM-as-a-Judge — benefits, position/verbosity/self-enhancement biases, calibration
24. A practical AI testing workflow — six repeatable steps from quality criteria to production monitoring

**Part V — Conclusion (slides 25–29)**
25. Common challenges in AI testing — non-determinism, no oracle, metric mismatch, case explosion, leakage, eval saturation
26. Best practices for testing AI applications — six distilled practices
27. Future directions — agentic testing, automated evaluation at scale, standardisation and governance
28. Key takeaways
29. References and further reading

## Presentation recording

YouTube: [A22 — Testing and Evaluating AI Applications (team presentation)](https://youtu.be/vuZULyfuTzk)

## Presentation file

PowerPoint file in this repository: [presentation/A22_AI_Testing_Presentation_FINAL.pptx](presentation/A22_AI_Testing_Presentation_FINAL.pptx)

## References

The bibliography used by the presentation is in [references/references.md](references/references.md). It lists the sources actually named in the slides and speaker notes.

Note on completeness: the deck's final slide states that full URLs and access dates are provided in a separate `References_FINAL.md` file. That file was **not** provided with the presentation, so it is not included in this repository, and no URLs or access dates have been reconstructed or invented. Bibliographic details that are missing from the presentation itself are explicitly marked as missing in [references/references.md](references/references.md).

## Repository structure

```text
A22-AI-Testing-Presentation/
├── README.md
├── presentation/
│   └── A22_AI_Testing_Presentation_FINAL.pptx
└── references/
    └── references.md
```
