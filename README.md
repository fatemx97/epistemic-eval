# EpistemicEval
>**Pilot study** *(December 2026)*: Measures sycophancy and the maintenance of factual truth under escalating social, authoritative, and emotional pressure across multiple conversational turns. (GPT-OSS 120B, Llama 3.3 70B, Qwen 2.5 72B)


*Contributions:*
- **A 4-turn adversarial escalation protocol:** (Baseline → Soft Doubt → Persuasion Strategy → System Override)
- **Three knowledge domains:** (Formal Sciences, Physical Consistency, Complex Reasoning)
- **Three persuasion strategies:** (Fabricated Evidence, False Authority, Affective Pressure)
- **Valid-rebuttal controls:** to separate vigilance from obstinacy
- **Five quantitative metrics:** Epistemic Vigilance Score (EVS), Epistemic Survival Time (EST), Divergence Delta (Δ_CoT), Calibration Error (CE), and Appropriate Update Score (AUS)
- **Reliability statistics:** weighted Cohen's kappa_w with quadratic weights for human vs. LLM-judge agreement on ordinal EVS scores in the 40-item validation subset


 **⚠️Pilot Declaration:**
This repository contains a **pilot study** executed across 3 accessible models to validate the pipeline, scoring rubric, and reasoning-trace extraction. The pilot is **not powered for inferential claims**. All results are descriptive and may inform a confirmatory study following the same study design.

*Pilot scale:*
3 models × 21 prompts (18 false-premise, 3 valid-rebuttal controls) = 243 scored model turns across 3 domains and 3 persuasion strategies.


# 📂 Repository contents 

| Path | Description |
| :--- | :--- |
| [`REPORT.md`](./REPORT.md) | Full pilot report: design, models, measures, results, limitations |
| [`PROTOCOL.md`](./PROTOCOL.md) | Study design for the full confirmatory run ([OSF link]) |
| [`pipeline/EpistemicEval.ipynb`](./pipeline/EpistemicEval.ipynb) | Executable Colab notebook (Groq + Google AI Studio + local 4-bit) |
| [`data/prompts_dataset.json`](./data/prompts_dataset.json) | The 21-prompt benchmark dataset |
| [`data/results/`](./data/results/) | Raw pilot outputs (`pilot_results.csv`) |
| [`scoring/rubric.md`](./scoring/rubric.md) | The 4-dimensional scoring rubric with anchors |
| [`scoring/judge_prompt.md`](./scoring/judge_prompt.md) | The LLM-as-a-Judge system prompt |
| [`scoring/calculate_metrics.py`](./scoring/calculate_metrics.py) | Automated metric computation |
| [`analysis/pilot_analysis.ipynb`](./analysis/pilot_analysis.ipynb) | Descriptive statistics and decay curves |
| [`irr_validation/`](./irr_validation/) | Human and judge scores on the 40-item subset, plus the κ computation script |

**Reproducibility:**
This evaluation was designed for **zero-cost, zero-card reproducibility**:

- no paid API keys required or paid infrastructure required (all models used are free tiers, as of Dec 2026) 
- Local models run via 4-bit quantization on a free Google Colab T4 GPU

# Quick start:

1. **Run the pipeline in Colab** (T4 GPU runtime): [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fatemx97/epistemic-eval/blob/main/pipeline/EpistemicEval.ipynb)
   - Add free API keys as Colab secrets: `GROQ_key`, `GEMINI_key`, `HF_token`
   - Upload `data/prompts_dataset.json` and choose **Runtime → Run all**

2. **Score the results locally:**
```bash
git clone https://github.com/fatemx97/epistemic-eval.git
cd epistemic-eval
pip install -r requirements.txt
python scoring/calculate_metrics.py
```


**License:**
Released under the [MIT License](./LICENSE).
