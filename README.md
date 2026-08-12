# LLM-as-a-Judge Bias Stress Test Lab

An interactive, deterministic explainer for detecting and calibrating bias in pairwise LLM evaluation.

The lab lets visitors:

- compare single-pass, paired-order, and audit-gate protocols
- swap candidate order and measure winner consistency
- tune position bias, verbosity bias, ballot variance, and rubric weights
- repeat synthetic ballots while separating stability from fairness
- blind candidate labels and require evidence
- trigger a human-review gate for close or order-sensitive decisions
- export the complete evaluation protocol as JSON

All displayed ballots are synthetic teaching outputs, not empirical benchmark claims.

## Run locally

Serve this directory with any static HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://127.0.0.1:8000/`.

## Public site

[lists.new/llm-as-a-judge-bias-stress-test-lab-20260812-164928](https://lists.new/llm-as-a-judge-bias-stress-test-lab-20260812-164928/)

## Sources

- Shi et al., [Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge](https://arxiv.org/abs/2406.07791)
- Wang et al., [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926)
- Zheng et al., [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- Stureborg et al., [Large Language Models are Inconsistent and Biased Evaluators](https://arxiv.org/abs/2405.01724)
