# ☑️ Lean Six Sigma

* **Git Hub Link:** https://github.com/arnabtrainer/Six_Sigma_Tutorial_2026 or https://tinyurl.com/2kd2we7j
<img width="167" height="171" alt="image" src="https://github.com/user-attachments/assets/52de7299-1f66-403b-9781-ac6d5f8f0f1b" />

**Illustrated learning manual · Presentation · Excel practical exercises · Interactive statistical demonstrations**

A practical, modular learning resource for understanding Lean Six Sigma and applying structured process improvement in manufacturing, service and business operations.

**Course materials:** Arnab – Corporate Trainings  
**Core course revision:** LSS-2026-12-R1 (12 December 2026)

## ✅ About the course

The course connects Lean thinking with data-driven problem solving through **DMAIC — Define, Measure, Analyze, Improve and Control**. It also introduces Design for Six Sigma (DFSS) and the DMADV roadmap for new products and processes.

The materials are belt-neutral and can be used for corporate workshops, guided practice or independent learning. Examples use fictional learning datasets; the methods should be adapted to actual organizational requirements.

## ✅ Learning objectives

By working through the course, learners can develop the ability to:

- Identify waste, variation and opportunities for process improvement.
- Define project scope, customer requirements and measurable CTQs.
- Plan reliable data collection and assess measurement variation.
- Calculate yield, DPMO and process capability indicators.
- Investigate possible root causes using graphical and statistical methods.
- Compare solutions, evaluate failure risks and plan pilots.
- Interpret control charts and establish sustainable control plans.
- Distinguish DMAIC from DMADV and use Excel and approved AI tools responsibly.

## ✅ Repository contents

Place the following files in the repository root to use the relative links below. The three core files form a synchronized course pack; the DPMO files are supplementary resources.

| Resource | File | Purpose |
|---|---|---|
| Learning manual | [Lean_Six_Sigma_Manual.docx](Lean_Six_Sigma_Manual.docx) | 90-page illustrated reference, 37 figures, examples, assessments and learning resources |
| Presentation | [Lean_Six_Sigma_Presentation.pptx](Lean_Six_Sigma_Presentation.pptx) | 120 slides with speaker notes for guided learning |
| Practical workbook | [Lean_Six_Sigma_Workbook.xlsx](Lean_Six_Sigma_Workbook.xlsx) | 30 worksheets, including 14 worked/practice pairs |
| DPMO study notes | [Understand_3_4_DPMO_Expanded_Corrected.md](Understand_3_4_DPMO_Expanded_Corrected.md) | Detailed derivations, formulas, benchmark tables and practice |
| Interactive DPMO tutorial | [Understand_3_4_DPMO_Expanded.html](Understand_3_4_DPMO_Expanded.html) | Browser-based probability and mean-shift demonstrations |
| DPMO demonstration workbook | [DPMO_Formula_Demonstration.xlsx](DPMO_Formula_Demonstration.xlsx) | Seven worksheets with editable inputs, calculations and charts |

## ✅ Curriculum

| Module | Topics | Manual pages |
|---|---|---:|
| 1. Foundations and Lean thinking | Process outcomes, roles, sigma levels, DOWNTIME, flow, 5S, Kaizen, error-proofing | 7–21 |
| 2. Define | Project charter, VOC, CTQ, SIPOC, VA/NVA/BNVA | 22–32 |
| 3. Measure: data and measurement systems | Data collection, sampling, MSA, measurement variation, denominators | 33–39 |
| 4. Measure: performance and capability | Descriptive statistics, histogram, yield, defects, DPMO, Cp/Cpk, within and overall variation | 40–43 |
| 5. Analyze | Pareto, Fishbone, 5 Whys, value-stream mapping, statistical method selection, regression and t-test | 44–51 |
| 6. Improve | Solution selection, impact–effort, FMEA, DOE introduction, pilots and before–after comparisons | 52–56 |
| 7. Control | Control plans, specification versus control limits, SPC, p-chart, signals and handover | 57–63 |
| 8. DFSS and DMADV | Roadmap selection, design concepts, verification and handover | 64–68 |
| 9. Integrated application | Project evidence, Excel practice and responsible AI assistance | 69–70 |
| 10. Assessment | 25 phase-wise MCQs and answer explanations | 71–78 |
| 11. Reference | Glossary and Excel formulas | 79–85 |
| 12. Further learning | Reflection and public learning resources | 86–90 |

## ✅ Practical Excel exercises

Open `START_HERE` in the main workbook. Each `Wxx` sheet contains a worked example; its corresponding `Pxx` sheet provides independent practice. Use `Manual_Examples` for additional illustrated calculations.

| Pair | Topic | Phase | Suggested day |
|---|---|---|---:|
| W02 / P02 | Lean waste identification | Lean | 1 |
| W01 / P01 | Project charter and CTQ | Define | 1 |
| W03 / P03 | Data cleaning and validation | Measure | 1 |
| W04 / P04 | Descriptive statistics | Measure | 1 |
| W07 / P07 | Histogram and distribution | Measure | 1 |
| W06 / P06 | Yield and DPMO | Measure | 1 |
| W12 / P12 | Cp/Cpk | Measure | 1 |
| W05 / P05 | Pareto analysis | Analyze | 2 |
| W08 / P08 | Root cause analysis | Analyze | 2 |
| W13 / P13 | Correlation and regression | Analyze | 2 |
| W14 / P14 | Welch two-sample t-test | Analyze | 2 |
| W09 / P09 | Weighted solution matrix | Improve | 2 |
| W10 / P10 | Before–after comparison | Improve | 2 |
| W11 / P11 | p-chart / SPC | Control | 2 |

## ✅ Supplementary learning: Why 3.4 DPMO?

For a normal process initially centered between fixed symmetric specification limits, with constant standard deviation, the expected two-tail DPMO is:

$$
\mathrm{DPMO}=[\Phi(-Z-s)+\Phi(s-Z)]\times 10^6
$$

Here, $Z$ is the original specification margin in standard deviations, $s$ is the signed mean shift in standard deviations, and $\Phi$ is the standard normal cumulative distribution function.

| Scenario | Expected DPMO (both tails) |
|---|---:|
| Centered ±3σ | 2,699.796063 |
| Centered ±6σ | 0.001973 |
| 6σ with +1.5σ shift | 3.397673 |
| 6σ with −1.5σ shift | 3.397673 |
| 4σ with +1.5σ shift | 6,209.684316 |

In Excel, with original sigma level in B2 and mean shift in B3:

```excel
=(NORM.S.DIST(-B2-B3,TRUE)+NORM.S.DIST(B3-B2,TRUE))*1000000
```

The 1.5σ shift is a benchmarking convention, not a universal law of process behavior. Model-based expected DPMO is distinct from observed DPMO calculated from actual defect counts and opportunities.

The supplementary workbook includes `Live_Demo`, `Scenario_Table`, `Benchmarks`, `Phi_and_Curves`, `Excel_Formulas`, `Bottle_Filling` and `Guide`. In the HTML tutorial, experiment with sigma levels and signed mean shifts, explore cumulative probability and compare the two defect tails.

## ✅ Suggested two-day learning pathway

A flexible 13-hour instructional pathway (6.5 hours per day, excluding breaks):

| Day | Coverage | Core presentation slides |
|---|---|---|
| 1 | Foundations, Lean, Define, Measure, knowledge check | 1–50; 91–100; 116–117 |
| 2 | Analyze, Improve, Control, DMADV, integrated application and assessment | 50–90; 101–115; 118–120 |

Slide 50 bridges Measure and Analyze. For a short workshop, demonstrate advanced statistical exercises and assign unfinished practice for independent learning. The materials are not restricted to this schedule.

## ✅ Getting started

1. Download or clone the repository and keep the companion files together.
2. Open the manual and follow the relevant chapter in the presentation.
3. Open the main Excel workbook in desktop Microsoft Excel and select `START_HERE`.
4. Study a worked example, change an input, interpret the result and restore the original value.
5. Complete the corresponding practice sheet independently.
6. Download the interactive HTML tutorial and open it locally in Chrome, Edge or another modern browser with JavaScript enabled. GitHub's ordinary file preview does not execute the tutorial's JavaScript.
7. Complete the assessment before consulting the answer explanations.

## ✅ Software and prerequisites

- Basic familiarity with spreadsheets and business processes is helpful.
- Microsoft Word, PowerPoint and Excel are recommended for the native Office files.
- A modern web browser is sufficient for the standalone HTML tutorial; no external JavaScript libraries are required.
- GitHub or a Markdown reader supporting pipe tables and mathematical notation can display the study notes. Math rendering varies by reader.
- No macros or specialized statistical software are required for the supplied Excel demonstrations.

## ✅ Responsible application and further learning

Use authorized or fictional data when experimenting with AI. Verify calculations, assumptions, denominators and conclusions against the original data. Do not treat association as proof of causation, capability as proof of stability, or an improved risk score as evidence that a control has been verified.

The manual and workbook contain additional public learning references, including NIST/SEMATECH, Microsoft and other educational resources. Start with the [NIST Engineering Statistics Handbook](https://www.itl.nist.gov/div898/handbook/) for statistical background.

## ✅ Assessment and certification

The course includes knowledge checks, worked examples and independent practice. Completion of these materials alone does not confer an externally accredited Lean Six Sigma belt or professional certification. Any formal assessment or certification requirements should be specified separately by the training provider.

* 🔴 **Assessment link for Day-1:** <https://bit.ly/4D3D89r> <br>
<img width="166" height="170" alt="image" src="https://github.com/user-attachments/assets/4dba4b18-3ce4-40e7-aad9-a858336c0442" />

* 🔴 **Assessment link for Day-2:** <https://bit.ly/4ALxGGd> <br>
<img width="167" height="170" alt="image" src="https://github.com/user-attachments/assets/e68fb833-db94-4f22-aedd-bc5c10912157" />

* 🔴 **Assessment link for Kaizen:** <https://bit.ly/2Nm8Kn0>
<img width="167" height="170" alt="image" src="https://github.com/user-attachments/assets/d90a0ad8-f90f-4fba-93c4-34e4e4bc10c1" />


## ✅ Attribution and usage

**Arnab – Corporate Trainings**  
Website: [www.arnabchakraborty.in](http://www.arnabchakraborty.in)

Retain the source acknowledgments in the learning materials. Before publishing publicly, confirm permission to distribute any third-party illustrations or other externally sourced content. No open-source or Creative Commons license is declared by this README; the repository owner should choose appropriate licensing terms before granting reuse rights.

## ✅ Screenshots:

<img width="1466" height="932" alt="image" src="https://github.com/user-attachments/assets/3907e1b2-036d-4638-9b2a-b8808419d7d2" />

