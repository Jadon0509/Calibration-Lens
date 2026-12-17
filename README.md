# Calibration Lens

Measure whether predicted probabilities match observed outcomes using reliability bins, ECE and Brier score.

**PROBABILITY ESTIMATION** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Calibration-Lens/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

One probability, binary outcome pair per line.

```text
0.05,0
0.15,0
0.21,1
0.36,0
0.45,0
0.58,1
0.67,1
0.77,0
0.85,1
0.92,1
0.98,0
```

## Design and trade-offs

Group forecasts into five equal-width bins. Each bar represents absolute calibration error. ECE weights gaps by bin size. Brier score averages squared probability errors. Small samples and bin choices can hide important variation.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| 1,1<br>0,0 | ECE 0.0% |
| 1,0 | ECE 100.0% |
| 0.5,2 | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
