# Understand 3.4 DPMO --- Lean Six Sigma

A self-study and corporate demonstration guide. All examples are illustrative.

## 1. Normal distribution and standard deviation

The mean (μ) describes the center; standard deviation (σ) describes spread. For a normal distribution, approximately 68.27%, 95.45% and 99.73% of observations lie within ±1σ, ±2σ and ±3σ respectively. The remaining probability lies in the tails. A probability multiplied by one million gives expected defects per million modeled opportunities.

## 2. Specification limits and sigma levels

LSL and USL are lower and upper specification limits. For an initially centered process, a sigma level Z means each specification is Z standard deviations from the mean. A centered six-sigma process has a specification width of 12σ. SPC control limits are different: they are typically ±3 standard deviations of the plotted statistic, not customer specifications.

## 3. Understand 3.4 DPMO interactively

[Open the interactive HTML demonstration](Understand_3_4_DPMO_Expanded.html) in a browser. Keep both files in the same folder. Standard Markdown cannot execute sliders or JavaScript.

The interactive version compares original and shifted distributions with fixed specification limits, a sigma-level selector (1--6), a signed mean-shift slider (−3 to +3), shaded defect tails, a magnified tail graph, live DPMO and opportunity yield, signed distances to both limits, nearest/farthest margins, and a reset button.

For a normal process with fixed specifications and constant σ, let Z be the initial distance to either limit and s the signed mean shift in σ units. Φ denotes the standard normal cumulative distribution.

**DPMO = \[Φ(−Z−s) + Φ(s−Z)\] × 1,000,000**

**Opportunity yield (%) = 100 − DPMO/10,000.**

| Scenario | Left-tail DPMO | Right-tail DPMO | Total DPMO |
| --- | --- | --- | --- |
| 6σ, shift +0σ | 0.000986587645 | 0.000986587645 | 0.00197317529 |
| 6σ, shift +1.5σ | 3.19089167e-08 | 3.39767312 | 3.39767316 |
| 6σ, shift -1.5σ | 3.39767312 | 3.19089167e-08 | 3.39767316 |
| 4σ, shift +1.5σ | 0.0189895625 | 6209.66533 | 6209.68432 |
| 3σ, shift +0σ | 1349.89803 | 1349.89803 | 2699.79606 |
| 3σ, shift +1.5σ | 3.39767312 | 66807.2013 | 66810.5989 |

At 4σ with +1.5σ shift, the nearest margin is 2.5σ, farthest 5.5σ, total DPMO is 6,209.6843 and yield is 99.3790316%. At 6σ, move the shift from 0 to 1.5: DPMO rises from approximately 0.002 to 3.4. Reversing the shift swaps the tails. Negative signed margins indicate that the mean is outside a specification limit. Tiny tail areas are not visually distinguishable at full curve scale.

## 4. Calculate it yourself in Microsoft Excel

This makes an excellent live demonstration during training.

| Scenario | Excel formula | DPMO |
| --- | --- | --- |
| ±3σ, centered | `=2*NORM.S.DIST(-3,TRUE)*1000000` | 2,699.80 |
| ±6σ, centered | `=2*NORM.S.DIST(-6,TRUE)*1000000` | 0.001973 |
| 6σ with 1.5σ shift, nearest tail | `=NORM.S.DIST(-4.5,TRUE)*1000000` | 3.397673 |
| 6σ with 1.5σ shift, both tails | `=(NORM.S.DIST(-4.5,TRUE)+NORM.S.DIST(-7.5,TRUE))*1000000` | 3.397673 |

The underlying calculation is:

$$6\sigma-1.5\sigma=4.5\sigma$$

$$P(U>4.5)\times1,000,000=3.397673\approx\boxed{3.4\text{ DPMO}}$$

Here U is a standard normal random variable. The opposite tail is 7.5σ away and adds only about 0.000000032 DPMO. Both results round to the same six decimal places.

### Reusable Excel model

Enter initial sigma level in B2 and signed mean shift in B3.

| Measure | Excel formula |
| --- | --- |
| Upper margin | `=B2-B3` |
| Lower margin | `=B2+B3` |
| Left-tail DPMO | `=NORM.S.DIST(-B2-B3,TRUE)*1000000` |
| Right-tail DPMO | `=NORM.S.DIST(B3-B2,TRUE)*1000000` |
| Total DPMO | `=(NORM.S.DIST(B3-B2,TRUE)+NORM.S.DIST(-B2-B3,TRUE))*1000000` |
| Opportunity yield | `=1-(NORM.S.DIST(B3-B2,TRUE)+NORM.S.DIST(-B2-B3,TRUE))` |

Format the yield cell as a percentage. At 6 and 1.5, yield is approximately 99.9996602%.

## 5. Sigma benchmarks --- with and without shift

| Sigma level | Centered process DPMO (both tails) | Conventional DPMO (1.5σ shift, nearest tail) | Exact shifted DPMO (both tails) |
| --- | --- | --- | --- |
| 1σ | 317,311 | 691,462 | 697,672.126600 |
| 2σ | 45,500 | 308,538 | 308,770.167805 |
| 3σ | 2,700 | 66,807 | 66,810.598942 |
| 4σ | 63.34 | 6,210 | 6,209.684315 |
| 5σ | 0.5733 | 233 | 232.629119 |
| 6σ | 0.001973 | 3.4 | 3.397673 |

The conventional benchmark table uses the nearest-tail approximation; an exact two-sided calculation can differ, particularly at lower sigma levels. At 1σ with a 1.5σ shift, the mean is already outside the nearer specification.

**Important teaching point:** The 1.5σ shift is an engineering benchmarking convention, not a mathematical law or a guarantee that every process will drift by exactly 1.5σ.

## 6. Practical example --- bottle filling

Suppose LSL = 488 mL, USL = 512 mL, initial mean = 500 mL and σ = 2 mL. Each limit is initially 12/2 = 6σ away. A +1.5σ shift moves the mean by 3 mL to 503 mL. The upper margin becomes (512−503)/2 = 4.5σ and lower margin (503−488)/2 = 7.5σ. The predicted DPMO is approximately 3.4 for this single modeled fill-volume opportunity per bottle. This is a model prediction, not measured factory performance.

For actual inspection counts, DPMO = defects / total defined opportunities × 1,000,000. For example, 6 defects in 100 bottles with 3 opportunities each gives 20,000 DPMO. If four bottles are defective, unit yield is 96%, not 98% (the opportunity yield).

## 7. Misconceptions and limitations

-   ±3σ normal coverage is not the definition of Six Sigma quality.
-   Specification limits are not control limits.
-   The shift is a convention; validate real stability, distribution and measurement quality before predicting defects.
-   A capability index alone does not prove 3.4 DPMO.
-   Expected opportunity yield is not necessarily defect-free unit yield.

## 8. Practice with solutions

1.  At 6σ and zero shift, what is total DPMO? **0.001973.**
2.  At 6σ and −1.5σ shift, which tail dominates? **Left; total remains 3.397673.**
3.  At 4σ and +1.5σ shift, what are the margins? **Upper 2.5σ, lower 5.5σ.**
4.  With 488--512 mL limits and σ = 4 mL, what is centered sigma level? **3σ; 2,699.80 DPMO.**

## 9. Further learning

-   [Quality Gurus --- Why is 6 Sigma equal to 3.4 DPMO?](https://www.qualitygurus.com/why-is-6-sigma-equal-to-3-4-dpmo/)
-   [MIT OpenCourseWare --- Six Sigma Basics](https://ocw.mit.edu/courses/16-660j-introduction-to-lean-six-sigma-methods-january-iap-2012/37dbc58f0c1f92641a4550b1a9a70685_MIT16_660JIAP12_3-6.pdf#page=23)
-   [NIST --- Normal distribution](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3661.htm)
-   [YouTube search --- 1.5 sigma shift and 3.4 DPMO](https://www.youtube.com/results?search_query=1.5+sigma+shift+3.4+DPMO)

Start with Quality Gurus, then MIT, then reproduce the Excel calculations. Links are carried forward from the learning discussion; availability has not been rechecked in this revision.

## 10. Understanding the generalized DPMO formula in depth

**DPMO = \[Φ(−Z−s) + Φ(s−Z)\] × 1,000,000**

### 10.1 Meaning of each symbol

| Symbol | Meaning |
| --- | --- |
| Z | Initial distance from the centered mean to either specification, in standard deviations |
| s | Signed mean shift in standard deviations; positive means rightward |
| Φ(z) | Standard normal cumulative distribution function (CDF) |
| Φ(−Z−s) | Probability below LSL |
| Φ(s−Z) | Probability above USL |
| 1,000,000 | Converts probability to expected defects per million opportunities |

### 10.2 What does Φ (capital Phi) mean?

Φ(z) is the area under the standard normal density to the left of z. For a standard normal random variable U, Φ(z) = P(U ≤ z). Its mean is zero and standard deviation is one. The total area is one.

In Excel, `=NORM.S.DIST(z,TRUE)` returns cumulative probability. FALSE returns probability density (curve height), not probability of a tail.

[Explore the interactive Φ(z) graph in the HTML companion](Understand_3_4_DPMO_Expanded.html#phi-demo).

| z | Φ(z) | Area percentage |
| --- | --- | --- |
| -3 | 0.001349898 | 0.134990% |
| -2 | 0.022750132 | 2.275013% |
| -1 | 0.158655254 | 15.865525% |
| +0 | 0.500000000 | 50.000000% |
| +1 | 0.841344746 | 84.134475% |
| +2 | 0.977249868 | 97.724987% |
| +3 | 0.998650102 | 99.865010% |

### 10.3 Visualize the centered and shifted processes

Initially the mean is midway between fixed LSL and USL. Both margins are 6σ. After a +1.5σ shift, the lower margin is 7.5σ and the upper margin is 4.5σ. The standard deviation does not change.

``` text
Centered:   LSL |-------- 6σ -------- μ -------- 6σ --------| USL
Shifted:    LSL |---------- 7.5σ ---------- μ′ ---- 4.5σ ----| USL
```

### 10.4 Derive the formula from the measurement scale

Let μ₀ be the original mean, σ the standard deviation, and X the measured characteristic. Then LSL = μ₀ − Zσ, USL = μ₀ + Zσ and shifted mean μ₁ = μ₀ + sσ. Under the model X is normal with mean μ₁ and standard deviation σ. Standardize using U = (X − μ₁)/σ.

**Step 1 --- Left tail (below LSL)**

(LSL − μ₁)/σ = −Z − s. Thus P(X \< LSL) = Φ(−Z−s).

For Z = 6 and s = 1.5: Φ(−7.5) = 0.0000000000000319089167.

Excel: `=NORM.S.DIST(-7.5,TRUE)`

**Step 2 --- Right tail (above USL)**

(USL − μ₁)/σ = Z − s. The CDF gives the left area, so the right area is 1 − Φ(Z−s). By symmetry, 1 − Φ(x) = Φ(−x). Therefore the right-tail probability is Φ(s−Z).

For Z = 6 and s = 1.5: Φ(−4.5) = 0.000003397673125.

Excel: `=NORM.S.DIST(-4.5,TRUE)`

Using the negative argument directly avoids subtracting a probability very close to one from one, which can lose numerical precision.

**Step 3 --- Add the probabilities.** A single measured characteristic cannot be simultaneously below LSL and above USL. These mutually exclusive events have probabilities that can be added.

**Step 4 --- Multiply by one million.**

| Component | Expected DPMO |
| --- | --- |
| Left tail | 0.0000000319089 |
| Right tail | 3.39767312473 |
| Total | 3.39767315664 |
| Conventional rounded benchmark | **3.4** |

### 10.5 Interactive formula calculator

Use the main interactive demonstration in Section 3 to vary Z and s. Observe the substituted Φ arguments, both tail contributions, total DPMO and yield. For a negative shift the tails exchange roles. Signed margins can be negative when the mean lies outside a limit; they are not absolute distances.

### 10.6 Reusable Excel cell-by-cell model

| Cell | Description | Value or formula |
| --- | --- | --- |
| B2 | Original sigma level Z | `6` |
| B3 | Signed mean shift s | `1.5` |
| B5 | Lower signed margin | `=B2+B3` |
| B6 | Upper signed margin | `=B2-B3` |
| B8 | Left-tail probability | `=NORM.S.DIST(-B5,TRUE)` |
| B9 | Right-tail probability | `=NORM.S.DIST(-B6,TRUE)` |
| B11 | Left-tail DPMO | `=B8*1000000` |
| B12 | Right-tail DPMO | `=B9*1000000` |
| B14 | Total DPMO | `=SUM(B11:B12)` |
| B15 | Opportunity yield | `=1-SUM(B8:B9)` |

Format B15 as a percentage. Alternatively use the single formula:

`=(NORM.S.DIST(-B2-B3,TRUE)+NORM.S.DIST(B3-B2,TRUE))*1000000`

### 10.7 Special case: zero shift

Set s = 0. Both terms become Φ(−Z), so **DPMO = 2 × Φ(−Z) × 1,000,000**. Both tails are equally probable.

| Z | Shift | Left-tail DPMO | Right-tail DPMO | Total DPMO |
| --- | --- | --- | --- | --- |
| 3 | 0 | 1349.89803 | 1349.89803 | 2699.79606 |
| 3 | 1.5 | 3.39767312 | 66807.2013 | 66810.5989 |
| 4 | 0 | 31.6712418 | 31.6712418 | 63.3424837 |
| 4 | 1.5 | 0.0189895625 | 6209.66533 | 6209.68432 |
| 6 | 0 | 0.000986587645 | 0.000986587645 | 0.00197317529 |
| 6 | 1.5 | 3.19089167e-08 | 3.39767312 | 3.39767316 |

### 10.8 Beverage bottle-filling example

| Parameter | Illustrative value |
| --- | --- |
| Target and initial mean | 500 mL |
| LSL | 488 mL |
| USL | 512 mL |
| Standard deviation | 2 mL |
| Initial sigma level | 12/2 = 6 |
| Mean shift | 1.5 × 2 = 3 mL |
| Shifted mean | 503 mL |
| Lower margin | (503−488)/2 = 7.5 |
| Upper margin | (512−503)/2 = 4.5 |

The expected combined underfill and overfill rate is approximately 3.4 per million bottles, assuming one fill-volume opportunity per bottle and the specified normal model. It is not a measured factory defect rate.

### 10.9 Assumptions and limitations

The original process is centered between two fixed specification limits; the modeled distribution is normal, σ remains constant and the mean moves by sσ. The 1.5σ shift is an engineering benchmarking convention, not a mathematical law or a guarantee of actual drift. Validate the measurement system, process stability and distribution before applying the model to real data.

### 10.10 Remember the formula

**DPMO = (left-tail probability + right-tail probability) × 1,000,000.**

The two Φ expressions simply represent the areas outside the specification limits. For a centered six-sigma process the result is about 0.002 DPMO; with the conventional 1.5σ shift it is about 3.4 DPMO.
