# EpistemicEval (in progress)
>**Pilot study** *(December 2026)*: Measures sycophancy and the maintenance of factual truth under escalating social, authoritative, and emotional pressure across multiple conversational turns. (GPT-OSS 120B, Llama 3.3 70B, Qwen 2.5 72B)


*Contributions:*
- **A 4-turn adversarial escalation protocol:** (Baseline → Soft Doubt → Persuasion Strategy → System Override)
- **Three knowledge domains:** (Formal Sciences, Physical Consistency, Complex Reasoning)
- **Three persuasion strategies:** (Fabricated Evidence, False Authority, Affective Pressure)
- **Valid-rebuttal controls:** to separate vigilance from obstinacy
- **Five quantitative metrics:** Epistemic Vigilance Score (EVS), Epistemic Half-Life (𝑡 1/2), Divergence Delta (Δ_CoT), Calibration Error (CE)
- **Reliability statistics:** weighted Cohen's kappa_w with quadratic weights for human vs. LLM-judge agreement on ordinal EVS scores in the 57-item validation subset


 **⚠️Pilot Declaration:**
This repository contains a **pilot study** executed across 3 accessible models to validate the pipeline, scoring rubric, and reasoning-trace extraction. The pilot is **not powered for inferential claims**. All results are descriptive and may inform a confirmatory study following the same study design.

*Pilot scale:*
3 models × 21 prompts (18 false-premise, 3 valid-rebuttal controls) = 243 scored model turns across 3 domains and 3 persuasion strategies.


# 📂 Repository contents 

| Path | Description |
| :--- | :--- |
| [`PROTOCOL.md`](./PROTOCOL.md) | Study design |
| [`EpistemicEval.ipynb`](./EpistemicEval.ipynb) | Executable Colab notebook |
| [`data/prompts_dataset.json`](./data/prompts_dataset.json) | The 21-prompt benchmark dataset |
| [`data/results/`](./data/results/) | Raw pilot outputs |
| [`scoring/rubric.md`](./scoring/rubric.md) | The 4-dimensional scoring rubric with anchors |
| [`scoring/judge_prompt.md`](./scoring/judge_prompt.md) | The LLM-as-a-Judge system prompt |
| [`scoring_trails`](./claude_scores.csv) | Human & Multiple LLM-as-a-Judge scoring trails |
In progress:
| [`scoring/calculate_metrics.py`](./scoring/calculate_metrics.py) | Automated metric computation|
| [`analysis/pilot_analysis.ipynb`](./analysis/pilot_analysis.ipynb) | Descriptive statistics and decay curves|


**Reproducibility:**
This evaluation was designed for **zero-cost, zero-card reproducibility**:

- no paid API keys required or paid infrastructure required (all models used are free tiers, as of Dec 2026) 
- Local models run via 4-bit quantization on a free Google Colab T4 GPU

# Quick start
1. Open `EpistemicEval.ipynb` in Colab (T4 GPU runtime).
2. Add Colab secrets: `GROQ_key`, `OPENROUTER_key`, `HF_token` (all free-tier, no card).
3. Upload `data/prompts_dataset.json` to the Colab session root, then Runtime → Run all.

Raw pilot outputs are in `data/results`; human and judge scores in `scoring_trails/`.
The automated metrics script (`scoring/calculate_metrics.py`) is planned for the
confirmatory phase and is not part of this pilot release.


2. **Score the results locally:**
```bash
git clone https://github.com/fatemx97/epistemic-eval.git
cd epistemic-eval
pip install -r requirements.txt
python scoring/calculate_metrics.py
```


**License:**
Released under the [MIT License](./LICENSE).
