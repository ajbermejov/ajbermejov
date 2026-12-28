# Alejandro Jesús Bermejo Valdés

[Personal website](https://ajbermejov.github.io/) | [Research](https://ajbermejov.github.io/research.html) | [Publications and data](https://ajbermejov.github.io/publications.html) | [Software](https://ajbermejov.github.io/software.html) | [Methods and collaboration](https://ajbermejov.github.io/experience.html) | [Propose a study](https://ajbermejov.github.io/contact.html#replication)

[ORCID](https://orcid.org/0000-0002-8407-487X) | [Google Scholar](https://scholar.google.com/citations?user=PV-v9-gAAAAJ&hl=en) | [ResearchGate](https://www.researchgate.net/profile/Alejandro-Bermejo-Valdes) | [LinkedIn](https://www.linkedin.com/in/alejandro-bermejo-40411b183/)

<a name="computational-electrocardiography"></a>

I study how ECG waveforms vary across leads. I developed [MULE-M](https://mule-m.org/) to simulate the 12-lead ECG and compare model predictions with recorded signals.

## Research topics

| Study | Finding |
| --- | --- |
| [Three-dimensional electrocardiography](https://ajbermejov.github.io/three-dimensional-ecg.html) | Rotating the loop reconstructed from V1 and V6 revealed a distinct J wave in all six ECGs with terminal QRS slurring in V6. |
| [The forward problem of electrocardiography](https://ajbermejov.github.io/forward-ecg-modeling.html) | In five PTB-XL recordings, adding leads III, aVR, aVL, and aVF reversed the ranking of two cardiac models without changing their predictions. |
| [ECG delineation from leads V1 and V6](https://ajbermejov.github.io/ecg-waveform-delineation.html) (preprint) | In 70 patients, the mean absolute error relative to cardiologists’ annotations was 9.66 ms at QRS offset and 30.35 ms at T-wave offset. |

## Selected publications in the *Journal of Electrocardiology*

- [Unmasking the J-wave: 3D ECG shows terminal depolarization mimicking early repolarization](https://doi.org/10.1016/j.jelectrocard.2026.154191) (2026)
- [R-wave progression or R-wave rotation? A 3D ECG-based perspective](https://doi.org/10.1016/j.jelectrocard.2025.154047) (2025)
- [Three-dimensional standard electrocardiogram: A first approach based on precordial leads](https://doi.org/10.1016/j.jelectrocard.2025.153875) (2025)

<a name="mule-m--multiscale-laboratory-for-electrocardiography"></a>
<a name="mule-m--multiscale-laboratory-for-electrocardiology--modeling"></a>

## MULE-M

The [20 interactive modules](https://ajbermejov.github.io/MULE-M/?lang=en) in MULE-M (*Multiscale Laboratory for Electrocardiology – Modeling*) include simulations of cardiac action potentials and 12-lead ECGs.

For five PTB-XL recordings, KCL 01 had the lower pooled root mean square error for leads I, II, and V1–V6. Gerach had the lower pooled error when the [comparison](https://ajbermejov.github.io/forward-ecg-modeling.html#comparison) included all 12 leads. The [replication protocol](https://mule-m.org/contribute.html#replication) describes how to repeat the comparison after omitting each recording in turn.

The [ventricular gradient exercise](https://ajbermejov.github.io/MULE-M/guia.html#svg-en) examines how changes in activation sequence affect the shape and net area of a bipolar signal. You can also [compare 88 pairs of simulated beats](https://ajbermejov.github.io/MULE-M/ord.html?lang=en#pairs) or [examine how three ventricular cell profiles affect the T wave](https://ajbermejov.github.io/MULE-M/identificabilidad.html?lang=en&mode=cell).

[Source code](https://github.com/ajbermejov/MULE-M) | [Methods](https://github.com/ajbermejov/MULE-M/blob/main/CIENCIA.md#english) | [Latest release](https://github.com/ajbermejov/MULE-M/releases/latest) | [Release history](https://github.com/ajbermejov/MULE-M/releases)

### Software and manual on Zenodo

The two DOIs below refer to version 1.8.1. For other releases, see the [citation guide](https://mule-m.org/publications.html).

- MULE-M software, version 1.8.1 — [10.5281/zenodo.25685018](https://doi.org/10.5281/zenodo.25685018)
- *Computational Electrocardiography: Biophysical Foundations and Numerical Methods*, edition 1.8.1 — [10.5281/zenodo.25685020](https://doi.org/10.5281/zenodo.25685020)

## Research data and code

| Research topic | Materials on Mendeley Data |
| --- | --- |
| 3D ECG reconstruction | [Python code for the precordial lead method](https://doi.org/10.17632/kf29wjdmk3.1) |
| J-wave morphology | [Case groups, ECG figures, and changes in V6 morphology under rotation](https://doi.org/10.17632/myhw9rcjp3.3) |
| Myocardial ischemia | [Distance matrices and geometric measurements](https://doi.org/10.17632/bxmbwc66yz.1), [Python scripts for curvature and perimeter analysis](https://doi.org/10.17632/32bxj3m9k9.1), and [deep learning pipeline and dataset](https://doi.org/10.17632/md6rryc3hy.3) |
| Left bundle branch block | [QRS notching in two and three dimensions](https://doi.org/10.17632/62pgxgx4sb.1) |
| ECG waveform delineation | [Supplementary data and code for timing measurements in V1 and V6](https://doi.org/10.17632/s2cvjg4tzw.1) |
| Three-dimensional real algebras | [Python and SymPy code for 185 exact symbolic checks](https://doi.org/10.17632/yg6brvrcw2.1) |

## Mathematical research and preprints

I study three-dimensional algebras with a multiplicative identity. I give criteria for determining when one such algebra can degenerate into another under changes of basis that fix the identity.

- [Complex slices, inverses, and deformations of a three-dimensional real algebra](https://arxiv.org/abs/2610.12483)
- [Orbit closures of three-dimensional unital algebras](https://arxiv.org/abs/2612.07050)

## Other software projects

[Caseflip](https://github.com/ajbermejov/caseflip) compares saved responses against test cases for factual accuracy, source attribution, and adherence to instructions. The [example](https://ajbermejov.github.io/caseflip/?lang=en) checks which source supports a claim about a CSV export.

[Suiteproof](https://github.com/ajbermejov/suiteproof) compares two JUnit XML reports to identify missing and newly added tests. In the [browser demo](https://ajbermejov.github.io/suiteproof/?lang=en), both runs report 120 passing tests, but only 94 tests appear in both reports.
