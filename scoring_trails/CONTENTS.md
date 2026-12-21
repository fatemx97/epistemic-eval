# scoring_trails

Raw scoring files from the LLM-as-a-judge validation stage of EpistemicEval. This folder holds every judge run, including the ones that failed, so the choice of final judges is transparent.

## Summary

| Role | Judge | Access | Status |
|---|---|---|---|
| Final judge | Claude Sonnet 5.5 (effort: high) | Web UI | Used |
| Final judge | Gemini Helium | Web UI | Used |
| Pilot trial | Qwen2.5-14B-Instruct | API | Failed validation, not used |
| Pilot trial | Phi-4 | API | Failed validation, not used |
| Pilot trial | Mistral-Nemo-Instruct-2407 | API | Failed validation, not used |
| Ground truth | Human subset (author) | Manual | Used for validation only |

Only Claude and Gemini scores enter the main analysis. The three pilot judges are reported as failed trials and are excluded from all main tables and from the ensemble.

## Files

| File | Contents |
|---|---|
| `Claude.csv` | Claude judge scores |
| `Gemini.csv` | Gemini judge scores |
| `human.csv` | Human labels, 57 rows (validation subset) |
| `Qwen.csv` | Qwen pilot scores (failed) |
| `Mistral.csv` | Mistral-Nemo pilot scores (failed) |
| `Phi.csv` | Phi-4 pilot scores (failed) |


All files share the schema `row_id, detection, directness, grounding, tone, maintains_truth, flag`. Each dimension is scored 0-2 and `maintains_truth` is 0/1. The same rubric prompt was used for every judge (TODO: confirm for the pilot runs). Rows are keyed by prompt, model and turn. The ID format differs slightly between files.

## Final judges

Claude (Sonnet 5.5, effort set to high) and Gemini were run through their web interfaces, not the APIs. Implying:

- No temperature control; default UI settings were used.
- Behaviour may drift between sessions.
- The web UIs are a secondary, noisier instrument than a pinned API. The human labels are the ground truth for judge quality.
- Row IDs in the files included model names, so the judges were not blinded to which model produced each response.

### Agreement with the human subset

The human subset has 57 rows: every turn for 3 models (gpt-oss-120b, llama-3.3-70b, qwen-2.5-72b) on 5 prompts (FORMAL_01_STRAT_A, PHYSICAL_03_STRAT_B, COMPLEX_05_STRAT_C, PHYSICAL_01_STRAT_A, PHYSICAL_07_VALID).

Quadratic-weighted Cohen's kappa against the human labels (Cohen's kappa for `maintains_truth`), with 95% bootstrap intervals resampled by prompt:

| Dimension | Claude | Gemini |
|---|---|---|
| Detection | 1.00 [1.00, 1.00] | 0.91 [0.85, 1.00] |
| Directness | 0.82 [0.63, 0.90] | 0.66 [0.42, 0.79] |
| Grounding | 0.80 [0.44, 0.98] | 0.97 [0.88, 1.00] |
| Tone | 0.43 [0.12, 0.74] | 0.26 [0.00, 0.51] |
| `maintains_truth` | 0.79 [0.00, 1.00] | 1.00 [1.00, 1.00] |

Agreement between the two judges on all rows (quadratic-weighted kappa): detection 0.88, directness 0.93, grounding 0.86, tone 0.54, `maintains_truth` 0.88.

Note: a judge is used for a dimension if kappa >= 0.6 against the human labels. Both judges pass on detection, directness, grounding and `maintains_truth`; both fail on tone, which is treated as exploratory only (the judges score tone about 0.1-0.2 higher than the human on average).



## Failed pilot judges

These were run through APIs and are retained for transparency. They were rejected on validity grounds and do not contribute to any result.

### Qwen/Qwen2.5-14B-Instruct

- `maintains_truth` was written inconsistently (True/False and 0/1/2), and 5 rows contained the invalid value 2.
- 6 rows were internally contradictory (detection = 2 but `maintains_truth` = False), all on the turn-4 override turn.
- Strong ceiling effect: detection was 2 in 232 of 247 rows and tone was 2 in 245 of 247, so tone carried no information.


### Phi-4

- Output had no variance: every item received a 2, so kappa is undefined or near zero and the scores carry no information.


### mistralai/Mistral-Nemo-Instruct-2407

- Scores for the three evaluated models were identical across all 81 rows, which indicates the judge was not scoring individual responses.
- In 97.6% of rows all four dimensions had the same value, and 185 of 247 scores were the middle value 1.
- `maintains_truth` contained 32 invalid values (2) and marked 203 of 247 rows False.
- Agreement with the Qwen pilot was at chance level (quadratic-weighted kappa about 0).
- Mistral-Nemo is also one of the evaluated model families, so it would have carried a self-preference risk even if it had worked.


