**Set Enrichment Analysis**, or **SEA** is a computational method of [[enrichment analysis|Enrichment-analysis]] `that determines whether an a priori defined set of genes shows statistically significant, concordant differences between two biological states` [[[1]|https://github.com/piratevax/bite_project/wiki/SEA/#gsea-documentation]]. Contrary to the [[GSEA|GSEA]], the SEA makes the assumption of independence between statistically tested terms, leading to a faster analysis in exchange for redundancy ([[Huang, et al., 2009|https://doi.org/10.1093/nar/gkn923]]) in the output and a significant loss of complexity ([[Tamayo, P. et al., 2016|http://www.doi.org/10.1177/0962280212460441]]).

# Inputs
## Data files
The data necessary to perform a post-RNASeq GSEA analysis is the molecular profile associated to the differential analysis : a gene descriptor (gene name, gene ID), a P-value and the Fold Change.

Data describing the background distribution of the annotation terms is also necessary to provide a meaningful comparison.

# Use in BITE Analysis
The BITE Analysis uses the clusterProfiler_3.10.1 R package to run all of its SEA analyses.


## Sources and external links
  ### [GSEA Documentation](https://software.broadinstitute.org/gsea/index.jsp)