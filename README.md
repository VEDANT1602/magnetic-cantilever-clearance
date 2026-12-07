# Reanalysis of published magnetic-strip measurements

Yan, Abbasi and Reis ran the bench experiment on three strips. I used the height and tip-angle markers they published in Figure 6 to test whether two weak-field readings could predict the rest of the deflection curve. Their paper describes the apparatus and specimens in sections 5.2 and 5.4. [Experiment and Figure 6](https://www.epfl.ch/labs/flexlab/wp-content/uploads/2022/05/98_Yan_IJSS_MagneticBeams.pdf#page=12) · [Article DOI](https://doi.org/10.1016/j.ijsolstr.2021.111319)

Measuring height and tip angle together gave the smaller average error in the first calibration window. Moving the calibration one field higher reversed the ranking. Each method predicted the same eighteen held-out heights on each of three strips.

| Calibration field indices | Two heights, at different fields | Height and angle, at the lower field |
| --- | ---: | ---: |
| 1 and 2 | 0.731% | 0.693% |
| 2 and 3 | 0.805% | 0.859% |

The entries are mean absolute prediction errors as a percentage of strip length. Field zero is the unloaded state. One strip accounted for 93% of the first window's net advantage, which makes the specimen-level results worth inspecting before choosing an instrument. [Per-strip fits](study/strip_results.csv) · [Leave-one-strip comparisons](study/specimen_influence.csv) · [Source and digitization notes](study/SOURCES.md)

Run `python study/verify.py` to recompute the table and the reading-sensitivity checks. The [digitizer and fit](study/strip_holdout.py) read the plotted points from the published PDF. The released tables contain fitted errors and specimen-level comparisons. Raw instrument readings and individual strip lengths are unavailable here. [Reproduction steps](study/README.md)

The root-level simulator covers an earlier numerical experiment.

Calibration sensitivity report by Vedant Thaker. [Edition history](study/PREPARATION.md) · [Technical-report catalog](https://github.com/VEDANT1602/research-library/blob/main/CATALOG.md)

[Paper (PDF)](manuscript.pdf) · [Editable text](manuscript.md) · [Methods and study files](study/README.md) · [Manuscript history](study/VERSION.md)

[Author-owned software license](LICENSE) · [Third-party terms](LICENSING.md) · [Previous version](https://github.com/VEDANT1602/magnetic-cantilever-clearance/tree/4069ff8c0ebc9231e7449619644380cbf1821a73)
