## Prompting to Maximize Investment Value

Large language models offer new possibilities for financial analysis, but their outputs are highly sensitive to how prompts are designed. This project investigates prompting strategies for LLM-assisted investment decision-making, comparing zero-shot, few-shot, and structured approaches to determine which yields the most reliable and actionable financial insights.

---

## Problem Statement

How should analysts structure prompts to extract high-quality investment analysis from an LLM? Poorly designed prompts produce vague or hallucinated outputs, while well-structured prompts can generate nuanced analysis comparable to expert judgment. The challenge is identifying systematic prompt engineering principles that translate to better investment value extraction.

---

## Scope of Work

- Design and test multiple prompting strategies (zero-shot, few-shot, chain-of-thought, structured templates) for investment analysis tasks
- Evaluate output quality across dimensions: specificity, factual grounding, analytical depth, and actionability
- Develop a technical appendix documenting quantitative evaluation of prompt variations
- Synthesize findings into practical guidelines for LLM-assisted financial analysis

---

## How I Achieved It

Multiple prompt variants were systematically designed and tested against investment analysis scenarios. Output quality was evaluated across structured criteria and documented in the Technical Appendix. Numerical scores and comparative results were compiled in `technical_appendix_rounded.xlsx`. Qualitative reflections on methodology and implications are captured in the Reflective Paper.

---

## Technical Stack

- Tools: Large Language Models (LLM-based prompt evaluation)
- Data: `technical_appendix_rounded.xlsx` (quantitative prompt evaluation results)
- Documentation: `Technical Appendix.pdf`, `Reflective Paper.pdf`

---

## Files

- `Technical Appendix.pdf` — quantitative evaluation framework and results across prompt variants
- `technical_appendix_rounded.xlsx` — supporting data and scoring tables
- `Reflective Paper.pdf` — analysis of findings, lessons learned, and recommendations for LLM use in investment contexts

---

## Results

Structured prompts with explicit role assignment, step-by-step reasoning instructions, and domain-specific output formatting outperformed generic zero-shot prompts across all evaluation dimensions. Few-shot examples that included both positive and negative illustrations of analytical quality produced the most consistent outputs. The project yielded a reusable prompting framework for financial analysis tasks with documented quality metrics.
