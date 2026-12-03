# Integration Lab: Does Integration Work?

## Overview

Integration aligns cells of the same type across datasets, but it can't tell
whether a difference between batches is technical or biological. In this lab
you will integrate three datasets, each showing a different relationship
between integration and biology:

| Case | Data | The question |
| --- | --- | --- |
| 1. Same cell types, different technologies | Pancreatic islets (`panc8`) | What does a successful integration look like, in plots and in metrics? |
| 2. Distinct cell populations | Jurkat and 293T cell lines | Can an integration method merge populations that should stay apart, and would you notice? |
| 3. A cell type missing from one batch | PBMCs (`pbmcsca`) | What happens to a cell type that has no match in the other batch? |

Most of the code is given. Chunks marked **Your turn** are for you to write.
Your job is to predict what should happen, check whether it did, and explain
why.

**All questions are in the two Rmd files**. Answer there, supporting every answer
with a plot, a table or a metric.

## What you are given

- `Part1.Rmd`: Cases 1 and 2
- `Part2.Rmd`: Case 3, and the questions that tie the three
  cases together


These are found in our class materials: 

- `cell_lines.rds`: the Jurkat, 293T and mixture cells, merged and labelled
- `pbmc_imbalance.rds`: three versions of the PBMC data (balanced, B cells
  removed from one batch, cytotoxic T cells removed from one batch). You will
  make a fourth version yourself.
- `panc8` is loaded from SeuratData

## Checklist: before trusting an integration

Use these as guiding principles in the future when you integrate your data. You do
not have to do this for this lab, though we walk through most of it. 

**Before integrating**

- [ ] Make a table of cell type (or expected cell type) by batch. Is every
      cell type present in more than one batch?
- [ ] Are conditions spread across batches, or does each batch hold a single
      condition?

**After integrating**

- [ ] **Batch mixing:** iLISI, CiLISI. Is mixing higher than before, but not
      higher than the design allows?
- [ ] **Biology preserved:** cLISI, cell-type silhouette and ARI, reported
      **per cell type**, not just overall.
- [ ] **Biological consistency:** a table of cell types by cluster, before and
      after. Did any cell types start sharing clusters?
- [ ] **The UMAP colored by cell type,** not only by batch.

**Before drawing conclusions**

- [ ] Run differential expression on the uncorrected counts, with batch or
      donor as a covariate where possible.
- [ ] Check any new or merged population against something the integration
      didn't use: markers, an independent label, or known biology.

## Decision record

Add an integration section to your decision record for each case:

| Choice | Case 1 | Case 2 | Case 3 |
| --- | --- | --- | --- |
| Batch variable |  |  |  |
| Integration method(s) |  |  |  |
| Labels used for evaluation, and where they came from |  |  |  |
| Checks run (from the checklist) |  |  |  |
| What changed after integration |  |  |  |
| Would you use this integration? Why? |  |  |  |