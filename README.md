# Replication: Do Workers Work More if Wages Are High? Evidence from a Randomized Field Experiment

Ernst Fehr and Lorenz Goette — *American Economic Review (2007)*.

This [stats.camp](https://stats.camp) repository preserves official AEA deposit
**116259, version V1**, for replication and engine compatibility testing.
**Status: executed on 2026-10-16 and again on 2026-10-17 with the native stats.camp engine from scratch copies; the package runs end to end.** The analysis do-files retain their original commands, paths, whitespace, encoding, and line endings.

## The study

Uses a randomized wage increase for bicycle messengers to study labor supply, shifts, effort, and loss aversion.

## Contents and entry points

Three small analysis scripts and their three paired datasets reproduce correlations, descriptive statistics, absorbed fixed-effect regressions, stored-estimate tables, and hypothesis tests. The README explains the anonymized messenger identifiers and the scope of figure inputs.

The original archive contains **8 original files** totaling
**223,607 bytes**. The source ZIP is
104,255 bytes. Research data and code are retained. Accompanying notes are adapted for stats.camp;
source documentation and preparation records are maintained separately.

Entry points for inspection:

- [replicate/dailycorrs.do](replicate/dailycorrs.do)
- [replicate/tables1to4.do](replicate/tables1to4.do)
- [replicate/tables5to6.do](replicate/tables5to6.do)

Package documentation adapted for stats.camp:

- [replicate/readme.txt](replicate/readme.txt)

## Setup and current scope

Run each script from `replicate/`, with a fresh or cleared stats.camp session between scripts because the deposited `use` commands do not specify `clear`. Each script reads the dataset with the same basename. The authors’ README states that some standard errors of descriptive means were computed in Excel.

The 2026-10-16 runs used scratch copies, so the figures, logs and intermediate
datasets in this repository are still the authors' deposited reference material.

## Inspect in stats.camp

These links open the deposited files for inspection. They do not establish
that the preserved paths, dependencies, or commands are executable in the browser.

- [replicate/dailycorrs.do](https://stats.camp/app?open=https%3A%2F%2Fgithub.com%2Fstats-camp%2Freplication-wages-labor-supply.git&file=replicate%2Fdailycorrs.do)
- [replicate/tables1to4.do](https://stats.camp/app?open=https%3A%2F%2Fgithub.com%2Fstats-camp%2Freplication-wages-labor-supply.git&file=replicate%2Ftables1to4.do)
- [replicate/tables5to6.do](https://stats.camp/app?open=https%3A%2F%2Fgithub.com%2Fstats-camp%2Freplication-wages-labor-supply.git&file=replicate%2Ftables5to6.do)

## Source integrity and attribution

- [Official deposit](https://www.openicpsr.org/openicpsr/project/116259/version/V1/view)
- [Deposit DOI](https://doi.org/10.3886/E116259V1)

Archive: `116259-V1.zip`. SHA-256:
`0c8fcdeae76ba8f0cb8ccd64c14abf3e22598f85c3ddcf82debba3c149c369f2`.

All original file hashes were checked after extraction. `.gitattributes` disables
Git line-ending normalization to preserve deposited bytes. Empty folders are
represented by `.gitkeep` files. The root README and Git attributes are stats-camp additions.

The deposited `LICENSE.txt` is retained without modification. It supplies the original code/data terms; this mirror does not relicense the research.

The study, code, and data remain credited to Ernst Fehr and Lorenz Goette; stats-camp maintains
this mirror and its preparation documentation.
