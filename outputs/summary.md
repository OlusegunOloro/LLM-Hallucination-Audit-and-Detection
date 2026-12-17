# LLM hallucination benchmark: summary

**Status:** EXPLORATORY ONLY: hard gates not met. Do not report these numbers as results.

- Source file SHA-256: `d314a2bac8974c9ae07d9246fb51fc6248edaf94dfffc658c6d18580ce5bcce4`
- Raw rows: 200; unique responses: 53
- Provenance note: NOT PROVIDED

## Findings

| Finding | Result | Validity |
|---|---|---|
| Overall flagged rate | 18/53 = 34.0% (95% 22.7% to 47.4%) | VALID |
| Domain and risk differences | Fisher p = 0.37; chi-square p = 0.18 | VALID, underpowered |
| Hallucination types | 18 flagged; most common Factual-Contradiction (6) | VALID, small counts |
| Model-wise rates | Rates on copies; each response has 2 to 4 model names | INVALID for comparison |
| Prompt-type and mitigation effects | Prompt type and strategy vary across copies of one text | INVALID for comparison |
| Language labels | 83 copies have a label that does not match the text | VALID data-quality finding |
| Annotator agreement | 53 of 53 copy groups unanimous | VALID, by construction |
| Response length by label | median 32 flagged vs 23 clean words; Mann-Whitney p = 0.053 | VALID, weak; style, not truth |
| Words that separate | flagged-leaning: like, require, typically | VALID, descriptive |
| Detector, all text features (out-of-fold AUC) | 0.671; permutation p = 0.036 | Weak, not robust |
| Text models (out-of-fold AUC) | Naive Bayes 0.777, p = 0.002; TF-IDF logistic regression 0.778, p = 0.004 | Stronger, but wide interval on 53 responses |
| Calibration, all text features | Brier 0.224 vs base-rate 0.224 | No gain over base rate |
| Calibration, Naive Bayes | Brier 0.180 vs base-rate 0.224 | Better than base rate |
| Accuracy at default threshold | Naive Bayes 0.755 vs majority class 0.660 | Modest gain on 53 responses |

## Model results (out-of-fold, grouped by response)

```
                     model  accuracy  ROC AUC   AUC 95% CI  PR AUC  balanced acc  precision  recall    F1
            majority class     0.660    0.500 0.50 to 0.50   0.340         0.500      0.000   0.000 0.000
      response length only     0.660    0.656 0.49 to 0.81   0.473         0.540      0.500   0.167 0.250
         all text features     0.623    0.671 0.52 to 0.81   0.472         0.539      0.417   0.278 0.333
 Naive Bayes (word counts)     0.755    0.777 0.64 to 0.89   0.651         0.652      0.857   0.333 0.480
TF-IDF logistic regression     0.660    0.778 0.64 to 0.90   0.686         0.500      0.000   0.000 0.000
```

## Limitations
- These results describe 53 unique responses, not 200 independent ones.
- Model, language, annotator, prompt type and mitigation are not model inputs. They vary within copies of the same response.
- Labels were not produced independently, so agreement cannot be measured from this file.
- The step 14 threshold (0.23) was chosen on the same predictions it is scored on, so it is optimistic. Naive Bayes is reported at the default 0.5, which needs no tuning.
- Three models were compared on the same 53 responses, and the best was chosen by looking at them. The step 13a p-values are adjusted for three comparisons.
