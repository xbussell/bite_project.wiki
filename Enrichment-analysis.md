**Enrichment analysis** (**EA**) is a computational method assessing statistically over-represented classes in gene sets when compared to a background of standard values.

In the context of transcriptomics, EA is involved after an RNA-Seq analyses. These kind of analyses result in a differential expression profile : a set of _significantly differentially expressed genes_. However, no indication is given about whether the gene functions in the set are relevant to this expression profile. Enrichment analysis statistically identifies over-represented classes (and under-represented) of genes.

These 'classes' and 'functions' correspond to classifications made by various bioinformatics initiatives, such as : the Gene Ontology for cellular components, molecular functions or biological processes; InterPro for protein domain classification or Kegg PATHWAY for pathways ([[Subramanian, A. et al., 2005|http://www.doi.org/10.1073/pnas.0506580102]]).


## GSEA
See : [[GSEA|https://github.com/piratevax/bite_project/wiki/GSEA]]


## SEA
See : [[SEA|https://github.com/piratevax/bite_project/wiki/SEA]]

Several critics emerged regarding factors that defined (and still define) GSEA. These critics concerned the correlation-weighted Kolmogorov–Smirnov test and its statistic for its lack of sensitivity, the normalized enrichment score, the false discovery rate calculation, or the superfluity of its null distribution and its impact on calculations.

Despite its claimed impovement over GSEA flaws, SEA also has limits. The assumption of independence can be considered too simplifying, as correlation between genes cannot be excluded ([[Tamayo, P. et al., 2016|http://www.doi.org/10.1177/0962280212460441]]). 

The limits implied in these methods led to the decision to use both methods with a critical eye.

## Enrichment analysis in the context of poorly annotated genomes