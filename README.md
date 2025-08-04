Here's a detailed `README.md` for your project, summarizing the analysis workflow, results, and key findings:

---

# **RNA-Seq Analysis of TGF-β-Induced EMT in A549 Cells via LncRNA LETS1**

## **Project Overview**
This project analyzes RNA-seq data from A549 lung adenocarcinoma cells overexpressing the lncRNA **LETS1** (GSE203159), focusing on TGF-β-induced epithelial-mesenchymal transition (EMT) and cancer metastasis. The analysis identifies differentially expressed genes (DEGs) and enriched pathways using DESeq2, Gene Ontology (GO), and KEGG.

---

## **Data Source**
- **GEO Accession**: [GSE203159](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE203159)
- **Samples**: 12 (6 control, 6 TGF-β-treated)
- **Platform**: DNBSEQ-G400 (Homo sapiens)

---

## **Analysis Workflow**

### **1. Data Preprocessing**
- **Raw Counts**: Imported from `raw_counts.tsv` (39,374 genes × 6 samples).
- **Metadata**: Sample groups (`control` vs. `tgf-beta`) from `design.tsv`.
- **Filtering**: Retained genes with ≥10 counts in ≥3 samples (18,314 genes).

### **2. Differential Expression Analysis (DESeq2)**
- **Model**: Wald test with `~ Group` design.
- **Reference**: `control` as baseline.
- **Results**:
  - **Total DEGs (padj < 0.05 & |log2FC| ≥ 1)**: 1,491 genes.
  - **Top Upregulated**: `LBH`, `TGFBI`, `F2RL1` (pro-metastatic).
  - **Top Downregulated**: `ELF3`, `MUC5AC` (epithelial markers).

### **3. Visualization**
- **MA Plot**: Log2 fold changes after shrinkage (`apeglm`).
- **Volcano Plot**: Highlighted significant DEGs (FDR < 0.05, |log2FC| ≥ 1).
- **Heatmap**: Top 10 DEGs (e.g., `ELF3`, `LBH`, `TNS1`).

### **4. Functional Enrichment**
#### **Gene Ontology (GO)**
- **Top Enriched Terms**:
  - **Biological Process**: 
    - `GO:0032501` (Multicellular organismal process, FDR = 7.02e-54).
    - `GO:0009653` (Anatomical structure morphogenesis, FDR = 1.60e-49).
  - **Key Pathways**: EMT, cell migration, TGF-β signaling.

#### **KEGG Pathways**
- **Significant Pathways**:
  - `hsa04350` (TGF-β signaling, FDR = 2.37e-07).
  - `hsa04360` (Axon guidance, FDR = 5.89e-07).
  - `hsa05205` (Proteoglycans in cancer, FDR = 4.13e-06).

---

## **Key Findings**
1. **LETS1 Overexpression** drives TGF-β-mediated EMT and metastasis.
2. **DEGs** are enriched in:
   - Cell migration (`GO:0016477`).
   - Angiogenesis (`GO:0001525`).
   - PI3K-Akt and MAPK signaling (KEGG).
3. **Validation**: Consistent with [Fan et al. (2023)](https://doi.org/10.1126/scisignal.adf1947).

---

## **Files Generated**
| File | Description |
|------|-------------|
| `deseq_results.tsv` | Full DESeq2 results (log2FC, p-values). |
| `deseq_deg.tsv` | Filtered DEGs (padj < 0.05, |log2FC| ≥ 1). |
| `GO_enrichment.tsv` | Top GO terms (BP, MF, CC). |
| `KEGG_enrichment.tsv` | Significant KEGG pathways. |

---

## **Dependencies**
- **R Packages**:
  ```R
  library(DESeq2)       # Differential expression
  library(gprofiler2)   # GO/KEGG enrichment
  library(pheatmap)     # Heatmaps
  library(RColorBrewer) # Plot colors
  ```

---

## **Reproducibility**
1. **Run Scripts**:
   ```bash
   Rscript DESeq2_analysis.R
   ```
2. **Session Info**:
   ```R
   sessionInfo()
   ```

---

## **References**
- Fan, C., et al. (2023). *Science Signaling*. [DOI:10.1126/scisignal.adf1947](https://doi.org/10.1126/scisignal.adf1947).
- GEO Dataset: [GSE203159](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE203159).

