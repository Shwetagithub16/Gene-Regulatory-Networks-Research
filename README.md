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
| `grn.py` | Analysis module for the perturbation atlas. Builds effect matrices, reach tables and overlap matrices for any switched-off gene, and draws ranked and grouped interactive charts. |
| `explore_gws.ipynb` | Working notebook. Column definitions, statistics, and the figures produced from `grn.py`. |
| `Data/Dataset_Notes.md` | Notes on each dataset: what the columns mean, how the files were joined, and where they were downloaded from. |
| `figures/` | Diagrams used in the reviews. |
| `Papers/` | Source manuscripts for the datasets analysed here. |

## The data

The central dataset is a whole-brain mouse perturbation atlas, in which one gene is switched off per nucleus using CRISPR and the whole transcriptome is then read. Results are reported per cell group, using Allen Brain Cell Atlas naming, so an effect can be traced to a specific brain region and cell type.

Two further resources are joined to it: a mouse-to-human gene mapping, and a gene-level disease annotation table carrying autism, intellectual disability and epilepsy scores.

The data files are large and are not tracked in this repository. Sources and download locations are recorded in `Data/Dataset_Notes.md`.

## Findings so far

- Switching off the Tsc2 gene changes 37 genes in cerebellar inhibitory neurons. Switching off the Tsc1 gene changes none, in the same cell group and at a comparable number of nuclei.
- The response to a switched-off Tsc2 gene is strongly region-specific. Of the 333 genes affected across the brain, 275 appear in a single cell group only.
- Cholesterol-pathway genes respond in the midbrain, thalamus, hypothalamus, pons and medulla, and not at all in the cerebellum. The cerebellar genes are synaptic instead, among them Shank3, Stxbp1 and Cacna1d, which carry high autism, intellectual disability and epilepsy scores.
- Of the cerebellar nuclei passing quality control, the majority are Purkinje cells, so the cerebellar result is not an artefact of the cell types the atlas captured.

## Running the analysis

```python
%load_ext autoreload
%autoreload 2
from grn import *

report("Tsc2")          # five summary tables for one switched-off gene
grouped_chart("Tsc2")   # affected genes by brain region
ranked_explorer()       # interactive explorer across all switched-off genes
```

## Status

Active work. The reviews are being written and revised as the analysis progresses.
