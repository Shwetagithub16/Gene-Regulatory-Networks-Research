# Tuberous Sclerosis Complex and the Cerebellum

## Contents

- [Background](#background)
- [Literature Review](#literature-review)
- [Proposed Work: A Causal Gene Regulatory Network of the Cerebellum](#proposed-work-a-causal-gene-regulatory-network-of-the-cerebellum)
- [What the Gene Regulatory Network Enables](#what-the-gene-regulatory-network-enables)
- [References](#references)

## Background

Tuberous sclerosis complex is a genetic disorder caused by a fault in either the TSC1 gene or the TSC2 gene. The TSC1 gene makes a protein called hamartin and the TSC2 gene makes a protein called tuberin. The two proteins bind together and hold back a cell growth system called the mechanistic target of rapamycin (mTOR) pathway, so a fault in either gene removes that brake. The fault is present in every cell of the body from birth, and the damage in the brain is not spread evenly. More than 80 percent of patients have seizures, up to 75 percent develop them before age two, intellectual disability is estimated at 44 to 64 percent, and autism spectrum disorder at 16 to 61 percent [1].

## Literature Review

- **Where the two genes are most active in the healthy human brain** [2]

  In a healthy person, both genes are most active in the cerebellum after birth and in the cortical plate before birth, and their partner genes in the mTOR pathway, meaning the genes whose products work together with hamartin and tuberin, are concentrated in the cerebellum as well. This was derived using statistical computational analysis of datasets. The partner genes come from GeneMANIA, which predicts gene relationships from existing databases, so that part is prediction carried over from prior literature. The authors describe the cerebellar link as a conjecture. No gene was disrupted anywhere in the study.

- **Cerebellar lesions track with a faulty TSC2 gene and not with a faulty TSC1 gene** [3]

  Cerebellar lesions were present in 34 of 112 patients on brain scans, all confined to the posterior lobe. A faulty TSC2 gene was present in 31 of those 34 (91 percent), against 49 percent of patients without cerebellar involvement. No patient with cerebellar involvement carried a faulty TSC1 gene.

  The association does not survive adjustment. After accounting for TSC2 status and cortical tuber count, cerebellar involvement was not an independent predictor of outcome, and tuber count was the only surviving marker. The association with autism was not significant (p = 0.35). Toldo and colleagues describe the role of cerebellar involvement as relatively marginal. The study is observational, so it reports association and not cause.

  The mouse atlas shows the same split, with no effect for the Tsc1 gene in cerebellar cells. That reached us through the summary in Sun et al. [4] and is verified against the atlas data directly, where switching off Tsc2 changes 37 genes in cerebellar inhibitory neurons (308 CB GABA) and switching off Tsc1 changes none.

- **Switching the genes off in cerebellar Purkinje cells in mice** [5], [6]

  Purkinje cells are the only output cells of the cerebellum. Switching off either gene in these cells alone in mouse, with the rest of the brain left intact, is enough to produce autism-like behaviour in mice; the cells become stressed, enlarge and die, and rapamycin prevents both the cell death and the behaviour. The cerebellum is therefore capable of causing the symptoms. Capable is not the same as responsible, since in patients cerebellar damage did not predict autism.

  This result sits in tension with the patient and atlas findings above, where a faulty TSC1 gene shows no cerebellar effect while Tsai and colleagues switched off the Tsc1 gene in Purkinje cells and obtained a behavioural phenotype. One candidate explanation: Purkinje cells are large with extensive branching, and may be under-represented among the atlas's cerebellar nuclei, in which case the atlas never tested the cells these two studies used. Checking which cell types the atlas captured in the cerebellum is a prerequisite for the work proposed below.

- **Switching off 1,947 disease genes across the whole mouse brain** [7], analysed by [4]

  1,947 disease genes switched off, one per nucleus, across 7,720,300 nuclei of the whole mouse brain, in living animals. 74 mice, injected at postnatal day 16 and harvested at postnatal day 37 to 44. Each nucleus carries a single disabled gene and works as its own experiment. Around 19,070 genes are read out in that same nucleus as the response, and every nucleus comes labelled with its cell type and its brain region.

  Method is single-nucleus RNA sequencing on the 10x Genomics Chromium GEM-X Flex platform (Apex/v2). Nuclei are fixed and permeabilized, then read with probes: a whole-transcriptome probe set, plus custom probes designed against each guide so the switched-off gene is identified in the same nucleus.

  Data hosted on Hugging Face [8], 205 gigabytes across 350 files.

  Sun and colleagues ran one artificial intelligence agent per gene over the same data and recovered 87.3 percent of the original findings without being shown them. The cerebellar result above was among them, tagged by the agents as having no supporting literature. That tag means retrieval failed, not that the literature is absent.

## Proposed Work: A Causal Gene Regulatory Network of the Cerebellum

The 2026 whole-brain atlas creates the first opportunity to build a gene regulatory network for tuberous sclerosis complex from perturbation data. 1,947 disease genes were switched off, one per nucleus, across 7,720,300 nuclei of the living mouse brain, every nucleus labelled by cell type and brain region [7]. Each gene was deliberately disrupted, so the recovered relationships run from cause to effect, which is the requirement a gene regulatory network rests on.

Earlier work mapped where the TSC1 and TSC2 genes are most active across brain regions using bulk tissue expression [2]. The atlas builds on that foundation and adds direction, together with resolution down to individual cell types.

The proposal is to build that network for the cerebellum.

The cerebellum is the right target for three reasons. Both genes reach their highest activity there after birth [2]. Switching either gene off in cerebellar Purkinje cells alone produces autism-like behaviour in mice [5], [6]. And a central unexplained observation in this area is cerebellar: cerebellar lesions track with a faulty TSC2 gene and not with a faulty TSC1 gene, although the two genes make halves of the same protein complex [3].

What the gene regulatory network can be used for:

- **Mapping what the TSC2 gene controls in cerebellar neurons**, directed and specific to cell type, measured from experiment.
- **Testing the asymmetry between the two genes.** Holding both out of training and predicting each one's effect separately will show whether the asymmetry follows from network position.
- **Ranking candidate drug targets** by position in the network. Rapamycin already works in this disease through a known pathway, so if the ranking puts that pathway near the top without being told about it, the method has found a known correct answer on its own.
- **Benchmarking conventional network inference.** Running a standard correlation-based method on the atlas control nuclei and scoring it against the perturbation results gives a direct comparison for a mammalian brain.

Scope limits, stated up front: the atlas is mouse, neurons only, collected in a single window between postnatal day 37 and 44. It carries no clinical outcomes, so any claim about patient prognosis requires separate human data.

## What the Gene Regulatory Network Enables

### Diagnosis and Prediction

Once built, the cerebellar gene regulatory network brings severity prediction within reach. Patients carrying the same TSC2 fault develop very differently, and the downstream genes are the place to look for that difference. The gene regulatory network will identify which genes the TSC2 gene controls in cerebellar neurons, and how far each one shifts when the gene is disrupted.

Proposed approach:

1. The gene regulatory network will identify which genes to measure. Of the roughly 19,000 genes in the dataset, it will identify those the TSC2 gene controls in cerebellar neurons, with the direction of each effect measured from experiment.
2. The list will be carried across to human blood. Mouse genes correspond to human genes through published lookup tables, and the mTOR pathway is conserved between the two species. Since the network is built in cerebellar neurons, the genes will be checked against public human blood expression data to establish which are switched on in blood cells. Those genes form the candidate list, and its size will be established early in the work.
3. Those genes will be measured in patients. A blood sample gives an activity level for each one, and the levels differ between individuals.
4. The outcome will be predicted from those levels, meaning whether a child develops autism, intellectual disability or severe epilepsy.
5. The prediction will be checked against recorded outcomes. Molecular EPISTOP followed 93 infants with tuberous sclerosis complex from birth to two years, sampling blood before seizures began and recording the epilepsy outcome for each child [9].


### Prevention

Two clinical trials have tested early treatment with vigabatrin, an anti-seizure drug, given before any seizure occurred. In the EPISTOP trial, early treatment delayed the first seizure from 124 days to 364 days [10]. In the PREVeNT trial, early treatment did not improve the children's thinking and learning at two years of age, and rates of epilepsy, including epilepsy that does not respond to medication, were the same with and without treatment [11]. The only measure that improved was a lower rate of infantile spasms, a seizure type specific to infancy.

1. The gene regulatory network can help predict what the faulty TSC2 gene does to the brain:

   - Switching off the TSC2 gene tells us which downstream genes are affected and how strongly each one is affected.
   - We can cluster these genes by their function using clustering techniques, for example genes involved in brain development, synapse formation or cell growth.
   - We can predict which outcome each cluster leads to, such as autism, intellectual disability or epilepsy, in two ways:
     - Compare each cluster with public lists of genes already known to cause each outcome. The Human Phenotype Ontology [12] links genes to outcomes such as intellectual disability and epilepsy, and SFARI Gene [13] lists genes linked to autism. A cluster that shares many genes with one of these lists is linked to that outcome.
     - Train a classifier. The genes in the lists above, already linked to autism, intellectual disability or epilepsy, can serve as the training examples. For each gene, measurements from the dataset can be used as the inputs: how strongly it responds, in which cell types, and how close it sits to the TSC2 gene in the network. The classifier can then predict which of the three a gene is most likely to lead to.
   - If most affected genes fall in the brain development cluster, the main effect of the faulty TSC2 gene is on brain development, which points to cognitive and developmental disability as the likely outcome. The genes in that cluster are then the targets for a preventive drug.

   The clusters may not separate cleanly, because some genes are linked to more than one outcome. In that case those genes connect several outcomes at once, which is itself a finding.

2. The atlas can also show which cell type to protect. Every nucleus in the atlas is labelled with its cell type, so we can measure how strongly each cerebellar cell type responds when the TSC2 gene is switched off, compared with control nuclei of the same type, and rank the cell types by how many genes change and by how much. The cell type hit hardest is where a preventive drug should act. This depends on which cerebellar cell types the atlas captured, since Purkinje cells may be under-represented.

3. The network can also identify which genes respond first to the loss of the TSC2 gene. Genes regulated directly by the TSC2 gene respond first, while genes further downstream change later as indirect effects. Ranking the affected genes by their distance from the TSC2 gene in the network separates these direct targets from the indirect effects. Preventive treatment can be best directed at the direct targets, since acting on them can stop the indirect effects before they spread through the network. The atlas records a single time point, between postnatal days 37 and 44, so this order is inferred from position in the network.

### Treatment

1. The damage travels from the faulty TSC2 gene to the genes linked to poor outcomes along chains of intermediate genes, and the network shows those chains. Blocking a gene part way along a chain cuts it, and a gene that sits on several chains cuts all of them at once. The aim is the fewest genes that cut every chain, which is a standard graph problem.

   Each gene to be blocked needs a drug, so the fewest genes could be found and targeted. A list of affected genes names them without showing which ones sit on several chains, so the network is what makes this possible. The chains have to be established first, since the data shows which genes are affected.

2. Treatment can be aimed at one cell type instead of the whole brain. Every nucleus in the atlas is labelled with its cell type, so we can find which cerebellar cell type carries most of the damage when the TSC2 gene is switched off, and which genes are active mainly in that cell type. A target that is active in the damaged cell type and quiet elsewhere would reach those cells and leave the rest. 

3. Treatment can be matched to which gene is faulty. The effects of switching off the TSC2 gene and the TSC1 gene can be compared in cerebellar neurons to establish whether the two faults damage the same genes. In patients, every cerebellar lesion occurred in someone with a faulty TSC2 gene [3], so a difference between the two would mean that cerebellum-directed treatment suits patients with a faulty TSC2 gene and that patients with a faulty TSC1 gene need a different target.

4. Different diseases may share the same treatment. Many other disease genes were switched off in the same dataset, so their effects can be compared with the effect of switching off the TSC2 gene. A gene from a different disease that produces a similar pattern of change in cerebellar neurons would share part of the same damage, and a drug acting on the shared genes could then serve both diseases.

### Monitoring

Monitoring in this disease is done by imaging. Brain scans are repeated every one to three years up to age 25 to watch for new tumours [14]. Treatment response is measured by whether tumours have shrunk on the next scan, and blood test can show how much drug is in the patient.

Blood sample can be used for monitoring the cerebellum, 

1. Ranking the affected genes by how strongly each one responds when the TSC2 gene is switched off, and keeping the ones detectable in blood, can give a list short enough for a clinical test.

2. Genes close to the TSC2 gene change first and genes further along the chains change later. A shift confined to the near genes indicates an early stage, and a shift reaching the distant genes indicates a later one. Blood measurements in current use report a level, high or low, so a stage would be new.

## References

1. Northrup H, Koenig MK, Pearson DA, Au KS. Tuberous Sclerosis Complex. In: GeneReviews. Seattle: University of Washington; last updated 1 August 2024. Bookshelf ID NBK1220. https://www.ncbi.nlm.nih.gov/books/NBK1220/
2. Li Y, et al. Regionally specific TSC1 and TSC2 gene expression in tuberous sclerosis complex. Scientific Reports. 2018;8:13373. doi:10.1038/s41598-018-31075-4
3. Toldo I, et al. Cerebellar lesions as potential predictors of neurobehavioural phenotype in tuberous sclerosis complex. Developmental Medicine and Child Neurology. 2019;61:1221-1228. doi:10.1111/dmcn.14313
4. Sun et al. 2026. doi:10.64898/2026.10.15.759436
5. Reith RM, et al. Loss of the tuberous sclerosis complex protein tuberin causes Purkinje cell degeneration. Neurobiology of Disease. 2011;43:113-122. doi:10.1016/j.nbd.2011.02.014
6. Tsai PT, et al. Autistic-like behaviour and cerebellar dysfunction in Purkinje cell Tsc1 mutant mice. Nature. 2012;488:647-651. doi:10.1038/nature11310
7. Shi et al. Genome-scale functional mapping of the mammalian whole brain with in vivo Perturb-seq. bioRxiv. 2026. doi:10.64898/2026.03.16.711480
8. PerturbAI Brain-Wide In Vivo CRISPR Atlas (v1.0). Hugging Face. https://huggingface.co/datasets/perturbai/wholebrain_crispr_atlas
9. Huschner F, et al. Molecular EPISTOP, a comprehensive multi-omic analysis of blood from Tuberous Sclerosis Complex infants age birth to two years. Nature Communications. 2023;14:7664. doi:10.1038/s41467-023-42855-6
10. Kotulska K, et al. Prevention of Epilepsy in Infants with Tuberous Sclerosis Complex in the EPISTOP Trial. Annals of Neurology. 2021;89:304-314. doi:10.1002/ana.25956
11. Bebin EM, Peters JM, Porter BE, et al. Early Treatment with Vigabatrin Does Not Decrease Focal Seizures or Improve Cognition in Tuberous Sclerosis Complex: The PREVeNT Trial. Annals of Neurology. 2023. doi:10.1002/ana.26778
12. Human Phenotype Ontology. https://hpo.jax.org
13. SFARI Gene. https://gene.sfari.org
14. Northrup H, et al. Updated International Tuberous Sclerosis Complex Diagnostic Criteria and Surveillance and Management Recommendations. Pediatric Neurology. 2021;123:50-66. doi:10.1016/j.pediatrneurol.2021.07.011
