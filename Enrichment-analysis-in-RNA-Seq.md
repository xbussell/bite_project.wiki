# Enrichment analysis in RNA-Seq

## General overview
RNA-Seq result in a differential expression profile : a set of _significantly differentially expressed_ genes. However, no indication is given about whether the gene functions in the set are relevant to this expression profile. **Enrichment analysis** assesses this by a statistical identification of under-represented and over-represented classes of genes.
These 'classes' and 'functions' correspond to classifications made by various bioinformatics initiatives, such as : the Gene Ontology for cellular components, molecular functions or biological processes; InterPro for protein domain classification or Kegg PATHWAY for pathways.


## GSEA
See : [[GSEA|https://github.com/piratevax/bite_project/wiki/GSEA]]


## SEA
See : [[SEA|https://github.com/piratevax/bite_project/wiki/SEA]]

Several critics emerged regarding factors that defined (and still define) GSEA. These critics concerned the correlation-weighted Kolmogorov–Smirnov test and its statistic for its lack of sensitivity, the normalized enrichment score, the false discovery rate calculation, or the superfluity of its null distribution and its impact on calculations.
Despite its claimed impovement over GSEA flaws, SEA also has limits. The assumption of independence can be considered too simplifying, as correlation between genes cannot be excluded. 

The limits that are implied in both methods led to the decision to use both methods with a critical eye.

## External Sources

## Subramanian, A. et al. (2005) ‘Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles’, Proceedings of the National Academy of Sciences Oct, 102 (43) 15545-15550. doi: 10.1073/pnas.0506580102

## Tamayo, P. et al. (2016) ‘The limitations of simple gene set enrichment analysis assuming gene independence’, Statistical Methods in Medical Research, 25(1), pp. 472–487. doi: 10.1177/0962280212460441.