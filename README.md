# RF Interference Analysis

Experiments in planning a wireless network buildout, combining radio frequency (RF) interference with net present value (NPV). This repository holds the development versions; [Site_Planning](https://github.com/mdnorris/Site_Planning) has the later code, and [tower_selection](https://github.com/mdnorris/tower_selection) is the shortest version to read first.

## Files

| File | Contents |
| --- | --- |
| `site_selection.py` | Early version of the selection algorithm, from 2019 |
| `build_year_ssa.py` | Adds a build year for each site |
| `site_selection_2.py` | Later version run by county segment |
| `segment_merge.py`, `segment_merge_v1.py` | Combine segments and calculate the final NPV |
| `npv_new_functions.py`, `xnpv.py` | NPV functions, including cell split costs |
| `ss_cudf_test.ipynb` | Compares pandas and RAPIDS cuDF load times on the GPU |

## Approach

Each candidate site is scored on the traffic it could serve and the cost to build and run it. Sites that overlap interfere with each other, so signal quality and NPV are recalculated as sites are added. Sites that stop paying for themselves are dropped.

## Status

This is archived research code. The input data is not included, so the scripts do not run as is.

**Stack:** Python, pandas, NumPy, RAPIDS cuDF
