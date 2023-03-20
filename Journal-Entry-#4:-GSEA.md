### Objective
Perform a GSEA (Gene Set Enrichment Analysis) preranked analysis using the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes.  
### Time Management

Date Started: 2023-03-20  
Data Completed:     
Estimated Time: 1.5 hours  
Actual Time:    

### Workflow
1. Download the ranked [gene list](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
2. Download geneset from Bader's lab geneset of symbols published at 1 March 2021 [geneset](http://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/) containing GOBP all pathways but no IEA.
3. Perform GSEA analysis by downloading software from [GSEA](https://www.gsea-msigdb.org/gsea/index.jsp)


### Questions

1. Explain the reasons for using each of the above parameters.  
* Maximum geneset size is set to 200: This helps to reduce the chances of detecting false-positive results and increases the robustness of the analysis by narrowing the range of the results.

* Minimum geneset size is set to 15: Gene sets with fewer genes may not be biologically meaningful and may have a higher false-positive rate.  

* Gene set permutation is set to the default 1000: This parameter shuffles the ranked gene list multiple times to create a null distribution of enrichment scores. This helps to determine the significance of the observed enrichment score.  

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

Mesenchymal sub type top gene set returned:  
1. What is its pvalue, ES, NES and FDR associated with it.  
2. How many genes in its leading edge?  
3. What is the top gene associated with this geneset.  

Immunoreactive subtype top gene set returned:  
1. What is its pvalue, ES, NES and FDR associated with it.  
2. How many genes in its leading edge?  
3. What is the top gene associated with this geneset.  

### References

> https://biit.cs.ut.ee/gprofiler/gost

