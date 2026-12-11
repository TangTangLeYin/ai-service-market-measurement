# Posted Prices and Task Costs in AI Service Markets

Analysis code and aggregate outputs accompanying **Posted Prices and Task Costs in AI Service Markets: A Measurement Framework**, by Jingming Shen, School of Economics, Fujian Normal University (2026).

## Download the complete research materials

Download **[IJIO_replication_code.zip](./IJIO_replication_code.zip)** and extract it to a folder. The archive contains 60 files: manuscript-specific analytical code, source-construction scripts, 29 aggregate CSV tables/results, a table-caption index, dependency versions and SHA256 checks.

From the extracted folder, run:

```sh
python verify_publication.py
```

This checks the 59 manifest entries and 29 aggregate CSV files using only the Python standard library. It does not reconstruct private source observations or rerun statistical estimation.

## Source data and scope

Historical frontend JSON, endpoint-level daily panels, event-level records, credentials, private correspondence, Word drafts and internal audit reports are **not included**. This is a code-and-aggregate-output repository, not a source-data-inclusive one-click replication archive. The extracted README explains required retained source inputs and the commands for numerical recalculation.

The archive includes all 12 estimates for the pre-specified 60/90-day quote-age sensitivity. Original baseline pairs remain fixed after filtering, and all six regressions within each cutoff share the same complete-case model-days. Quote age is a tariff-update proxy, not verified endpoint survival or retirement.

Paths in the public analytical export have been made configurable/relative; unrelated-paper and Word-build modules are excluded. Aggregate CSV numbering follows physical table order; `TABLE_INDEX.csv` maps files to publication table captions.

## Citation and licensing

Please cite the accompanying manuscript and the repository commit used. The manuscript is not represented as accepted or published. No additional open-source license has been selected; public visibility does not confer a redistribution license for third-party records.
