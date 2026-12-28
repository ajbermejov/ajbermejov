# Alejandro Jesús Bermejo Valdés

[Personal website](https://ajbermejov.github.io/) | [Research](https://ajbermejov.github.io/research.html) | [Publications and data](https://ajbermejov.github.io/publications.html) | [Software](https://ajbermejov.github.io/software.html) | [CVs](https://ajbermejov.github.io/experience.html#cv) | [Contact](https://ajbermejov.github.io/contact.html)

[ORCID](https://orcid.org/0000-0002-8407-487X) | [Google Scholar](https://scholar.google.com/citations?user=PV-v9-gAAAAJ&hl=en) | [ResearchGate](https://www.researchgate.net/profile/Alejandro-Bermejo-Valdes) | [LinkedIn](https://www.linkedin.com/in/alejandro-bermejo-40411b183/)

<a name="computational-electrocardiography"></a>

I provide prehospital care as an emergency physician with the 061 service in La Rioja, Spain. My research in computational electrocardiology focuses on how the same cardiac electrical event can produce different waveforms across ECG leads.

I reconstruct ECG waveforms in three dimensions from the precordial leads. In my [study of the J wave](https://doi.org/10.1016/j.jelectrocard.2026.154191), I found that a distinct J wave in V6 could appear as slurring at the end of the QRS complex when I rotated the reconstructed loop. The [figures and analysis code](https://doi.org/10.17632/myhw9rcjp3.3) are available on Mendeley Data.

<details lang="es">
<summary>Leer en español</summary>

<a name="electrocardiografía-computacional"></a>

Trabajo como médico de urgencias extrahospitalarias en el 061 de La Rioja. Mi investigación en electrocardiología computacional se centra en cómo cambia la morfología del ECG según la derivación y el ángulo de observación.

A partir de las derivaciones precordiales reconstruyo las ondas del ECG en tres dimensiones. En el [estudio sobre la onda J](https://doi.org/10.1016/j.jelectrocard.2026.154191), al rotar un mismo bucle observé que una onda J bien definida en V6 podía aparecer como un empastamiento de la porción terminal del QRS en otra proyección. Los [datos del estudio](https://doi.org/10.17632/myhw9rcjp3.3) permiten examinar estas rotaciones.

<a name="mule-m--laboratorio-multiescala-de-electrocardiografía"></a>

### El laboratorio MULE-M

Desarrollé [MULE-M](https://mule-m.org/) para investigar y enseñar cómo se genera el ECG de 12 derivaciones a partir de la actividad eléctrica cardíaca. En un [experimento con cinco ECG de PTB-XL](https://mule-m.org/contribute.html), el orden de los modelos KCL 01 y Gerach se invirtió al incluir cuatro derivaciones adicionales en el cálculo del error, sin cambiar las predicciones.

La [última versión del laboratorio](https://github.com/ajbermejov/MULE-M/releases/latest) está disponible en GitHub. Zenodo conserva por separado el [software](https://doi.org/10.5281/zenodo.25685018) y el [manual científico](https://doi.org/10.5281/zenodo.25685020) de la versión 1.8.1.

También estudio las [álgebras reales de dimensión tres](https://arxiv.org/abs/2610.12483) y las [clausuras de órbitas de álgebras con unidad](https://arxiv.org/abs/2612.07050). Los enlaces a los artículos, los datos y el código se recogen a continuación.

</details>

## Selected publications in the *Journal of Electrocardiology*

- [Unmasking the J-wave: 3D ECG shows terminal depolarization mimicking early repolarization](https://doi.org/10.1016/j.jelectrocard.2026.154191) (2026)
- [R-wave progression or R-wave rotation? A 3D ECG-based perspective](https://doi.org/10.1016/j.jelectrocard.2025.154047) (2025)
- [Three-dimensional standard electrocardiogram: A first approach based on precordial leads](https://doi.org/10.1016/j.jelectrocard.2025.153875) (2025)

<a name="mule-m--multiscale-laboratory-for-electrocardiography"></a>
<a name="mule-m--multiscale-laboratory-for-electrocardiology--modeling"></a>

## MULE-M

I developed [MULE-M (Multiscale Laboratory for Electrocardiology – Modeling)](https://mule-m.org/) for research and teaching. Its [20 interactive modules](https://ajbermejov.github.io/MULE-M/?lang=en) trace a simulated heartbeat from the action potential of a single cardiac cell to the 12-lead ECG.

I used five ECGs from PTB-XL to examine how lead selection affects the comparison of two cardiac models. With leads I, II, and V1–V6, KCL 01 had a lower pooled root mean square error than Gerach. Adding III, aVR, aVL, and aVF reversed the ranking even though the model predictions were unchanged. The [data and protocol](https://mule-m.org/contribute.html) allow others to repeat the analysis and vary the weight assigned to those four leads.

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
| Waveform segmentation | [Supplementary data and code for timing measurements in V1 and V6](https://doi.org/10.17632/s2cvjg4tzw.1) |
| Three-dimensional real algebras | [Python and SymPy code for 185 exact symbolic checks](https://doi.org/10.17632/yg6brvrcw2.1) |

## Mathematical research and preprints

I study three-dimensional algebras with a multiplicative identity. My recent work gives criteria for determining when one such algebra can degenerate into another while the identity remains fixed.

- [Complex slices, inverses, and deformations of a three-dimensional real algebra](https://arxiv.org/abs/2610.12483)
- [Orbit closures of three-dimensional unital algebras](https://arxiv.org/abs/2612.07050)

## Other software projects

[Caseflip](https://github.com/ajbermejov/caseflip) compares saved responses against test cases for factual accuracy, source attribution, and adherence to instructions. The [example](https://ajbermejov.github.io/caseflip/?lang=en) checks which source supports a claim about a CSV export.

[Suiteproof](https://github.com/ajbermejov/suiteproof) compares two JUnit XML reports to identify missing and newly added tests. In the [browser demo](https://ajbermejov.github.io/suiteproof/?lang=en), both runs report 120 passing tests, but only 94 tests appear in both reports.
