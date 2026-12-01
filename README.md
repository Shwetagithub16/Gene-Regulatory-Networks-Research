# Tuberous Sclerosis Complex and the Cerebellum

Building a causal gene regulatory network for tuberous sclerosis complex in the cerebellum, and reviewing what is already established about gene regulatory networks in disease.

## What this project is about

Tuberous sclerosis complex is a genetic disorder caused by a fault in either the TSC1 gene or the TSC2 gene. The fault is present in every cell from birth, yet the damage in the brain is uneven, and the cerebellum shows a pattern that the two genes do not share: cerebellar lesions in patients track with a faulty TSC2 gene and not with a faulty TSC1 gene.

This work asks which genes the cerebellum regulates downstream of those two genes, and builds that regulation into a network. The network is then examined across four areas: diagnosis and prediction, prevention, treatment, and monitoring.

Every statement in the written documents is tied to a published source or verified directly against the data.

## Contents

| File | What it holds |
|---|---|
| `Tuberous_Sclerosis_Complex.md` | The main review. Background on the disorder, the literature on the cerebellum, the proposed network, and what the network enables for diagnosis, prevention, treatment and monitoring. |
| `GRN_Review.md` | A broader review of gene regulatory networks: definitions, components, graph neural networks, prediction methods, datasets, and the cancer work where such networks are already established. |
| `figures/` | Diagrams used in the reviews and in the analysis below. |

## The data

The central dataset is a whole-brain mouse perturbation atlas, in which one gene is switched off per nucleus using CRISPR and the whole transcriptome is then read. Results are reported per cell group, using Allen Brain Cell Atlas naming, so an effect can be traced to a specific brain region and cell type.

Two further resources are joined to it: a mouse-to-human gene mapping, and a gene-level disease annotation table carrying autism, intellectual disability and epilepsy scores.

The data files are large and are not held in this repository.

## Findings so far

- Switching off the Tsc2 gene changes 37 genes in cerebellar inhibitory neurons. Switching off the Tsc1 gene changes none, in the same cell group and at a comparable number of nuclei.
- The response to a switched-off Tsc2 gene is strongly region-specific. Of the 333 genes affected across the brain, 275 appear in a single cell group only.
- Cholesterol-pathway genes respond in the midbrain, thalamus, hypothalamus, pons and medulla, and not at all in the cerebellum. The cerebellar genes are synaptic instead, among them Shank3, Stxbp1 and Cacna1d, which carry high autism, intellectual disability and epilepsy scores.
- Of the cerebellar nuclei passing quality control, the majority are Purkinje cells, so the cerebellar result is not an artefact of the cell types the atlas captured.

## Data Analysis

The analysis runs on `GWS_results.csv`, an extract of the differential expression results from the whole-brain CRISPR perturbation atlas of Shi and colleagues, cut at an adjusted p-value of 0.05. It holds one row per gene that changed significantly, for each switched-off gene in each cell group.

Source repository: [perturbai/wholebrain_crispr_atlas](https://huggingface.co/datasets/perturbai/wholebrain_crispr_atlas)

Full unfiltered results, from which the extract is taken: [wilcoxon_de_results_group_name_final_data_no_multi_guide_cells.parquet](https://huggingface.co/datasets/perturbai/wholebrain_crispr_atlas/resolve/main/analysis/2603_shi_manuscript/diff_expr_genes/wilcoxon_de_results_group_name_final_data_no_multi_guide_cells.parquet)

### How far each switched-off gene reaches

Switching off Tsc1 changes 760 genes across 15 cell types, while Tsc2 changes 333 genes across 8 cell types. Several knockouts above them contribute to either breaking down damaged proteins or splicing mechanisms which disturb thousands of genes at once. The scale of Tsc1 and Tsc2 is interpretable.

![Genes affected by each knockout](figures/diagram1.png)

### Size of change against reliability

Effect size and statistical evidence carry almost unrelated information in this dataset, correlating at 0.18. A large fold change gives no assurance that a result is reliable, so both measures have to be applied when selecting which connections to carry into a network.

![Effect size against reliability](figures/diagram2.png)

### What a switched-off Tsc2 gene changes, by cell group

The effects of switching off Tsc2 are strongly regional. As highlighted in the figure, I aim to focus specifically on the genes affected in the cerebellum since studies have shown that their mutation is associated with autism and epilepsy.

![Tsc2 switched off, strongest genes in each cell group](figures/diagram3.png)

## Status

Active work. The reviews are being written and revised as the analysis progresses.
