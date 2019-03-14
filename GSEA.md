**Gene Set Enrichment Analysis**, or **GSEA**, is `a computational method that determines whether an a priori defined set of genes shows statistically significant, concordant differences between two biological states`.[[[1]|https://github.com/piratevax/bite_project/wiki/GSEA/#gsea-documentation]].
The method is developed and maintained by the Broad Institute.
The GSEA compares molecular profile data against a gene set database to provide an [[enrichment analysis|https://github.com/piratevax/bite_project/wiki/Enrichment-analysis]].

# Inputs
## Data files
The data necessary to perform a post-RNASeq GSEA analysis is the molecular profile associated to the differential analysis : a gene descriptor (gene name, gene ID), a P-value and the Fold Change.

Data describing the background distribution of the annotation terms.

# Use in BITE Analysis
The Broad Institute deploys multiple ways to run GSEA[[[2]|https://github.com/piratevax/bite_project/wiki/GSEA/#gsea-tutorial]]. The BITE Analysis uses the clusterProfiler_3.10.1 R package to run all of its GSEA analyses.

# Sources and external links
### [GSEA Documentation](https://software.broadinstitute.org/gsea/index.jsp)
### [[GSEA Tutorial|https://software.broadinstitute.org/gsea/doc/desktop_tutorial.jsp]]