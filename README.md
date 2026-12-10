# Decision Theory & ROC Lab

An interactive study guide for §5.1–5.1.3.2 of Kevin P. Murphy, *Probabilistic Machine Learning: An Introduction*
(Bayesian decision theory: loss, risk and optimal policies, zero-one loss, cost-sensitive classification, the reject option, then ROC curves, class confusion matrices, AUC and EER).

**Live:** https://isaackrallison.github.io/roc-curve/

Every section has an **Explain it** box at four levels (Kid, High school, Undergrad, Grad / MLE), switchable globally from the top bar.

- **5.1–5.1.1 Basics:** the COVID-19 treatment example, live. Set prevalence, sensitivity, specificity, drug cost and QALYs; Bayes' rule gives p(COVID | test), Eq. 5.1 gives each action's risk, and Tables 5.1–5.2 update (the defaults reproduce the book's numbers). Presets for "drug costs 5" and "sensitivity 0.975" flip the old-positive decision, as in the text.
- **5.1.2.1 Zero-one loss:** three Gaussian classes along a line. Drag the probe to compare p(ŷ | x) with the zero-one risk 1 − p(ŷ | x); a strip shows the MAP regions. A prior slider shows MAP vs "ignore the prior" vs "always B", with exact error rates.
- **5.1.2.2 Cost-sensitive classification:** edit the 2×2 loss matrix (Eq. 5.8). The two risk lines cross at the threshold (Eq. 5.10, 1/(1 + c) for zero diagonal), and 2,000 simulated calibrated cases confirm it by brute force.
- **5.1.2.3 The reject option:** Figure 5.1 live. λr, λe and the posterior slope set λ* = 1 − λr/λe and the reject band; drag to compare the three risks, see coverage and error on accepted cases, and an average-loss vs threshold curve minimized at Chow's λ*.
- **5.1.3 ROC curves:** the original experiments. Drag the threshold on two score distributions and watch the ROC point, confusion matrix and cost-optimal point move; then build an ROC curve by hand, one example at a time.
- **5.1.3.1 Class confusion matrices:** the TPR/FPR/TNR/FNR decoder, plus Tables 5.3, 5.4 and 5.5 computed from 40 scored examples with the book's τ (Eq. 5.16). Multiply the negatives and watch row rates stay put while precision and the other column rates move.
- **5.1.3.2 AUC and EER:** Figure 5.2(a) live with two binormal systems, AUC shading and EER points; presets include two curves with the same AUC that cross. A 10×10 pair grid shows AUC as the fraction of correctly ordered (positive, negative) pairs, matching the area under the empirical ROC, with random pair draws.
- 38 level-tagged section questions with explanations, 13 randomized practice questions, and a cheat sheet.

Single self-contained `index.html`, no build step. Loads Google Fonts and MathJax from cdnjs. Every data set except the "new random test set" button and the randomized practice quiz is synthetic and generated in the page from fixed seeds.
