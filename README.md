# Which two measurements predict a magnetic strip's deflection?

Measuring height and tip angle together gave the smaller average error in the first calibration window. Moving the calibration one field higher reversed the ranking. Each method predicted the same eighteen held-out heights on each of three strips.

| Calibration field indices | Two heights, at different fields | Height and angle, at the lower field |
| --- | ---: | ---: |
| 1 and 2 | 0.731% | 0.693% |
| 2 and 3 | 0.805% | 0.859% |

The entries are mean absolute prediction errors as a percentage of strip length. Field zero is the unloaded state. The data were digitized from Figure 6 of Yan, Abbasi and Reis. One strip accounted for 93% of the first window's net advantage, which makes the specimen-level results worth inspecting before choosing an instrument. [Per-strip fits](study/strip_results.csv) · [Leave-one-strip comparisons](study/specimen_influence.csv) · [Source and digitization notes](study/SOURCES.md)

Run `python study/verify.py` to recompute the table and the reading-sensitivity checks. Starting from the published figure requires the [source PDF and extraction procedure](study/README.md). The root simulation is an earlier calibration study.

Calibration sensitivity report by Vedant Thaker, Independent Researcher, Jeffersonville, Indiana, USA. Revised November 24, 2026. [Preparation record](study/PREPARATION.md)

[Paper (PDF)](manuscript.pdf) · [Editable text](manuscript.md) · [Methods and study files](study/README.md) · [Manuscript history](study/VERSION.md)

[Author-owned software license](LICENSE) · [Third-party terms](LICENSING.md) · [Previous version](https://github.com/VEDANT1602/magnetic-cantilever-clearance/tree/4069ff8c0ebc9231e7449619644380cbf1821a73)
