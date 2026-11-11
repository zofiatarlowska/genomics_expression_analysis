# Genomic Expression & Protein Homology Analysis

A computational genomics pipeline investigating breast cancer biomarkers from microarray data to protein sequence alignment and unsupervised dimensionality reduction.

---

## Project Overview
This project analyzes gene expression data from the **GEO dataset GSE109169**, containing paired breast tumor and adjacent normal tissue samples from patients with early-onset breast cancer (50 samples, 19,076 probe-level features). 

The goal was to identify significantly deregulated genes and perform downstream functional, structural, and evolutionary homology analyses.

---

## Pipeline Architecture
1. **Differential Expression Analysis:** Applied paired two-sample *t*-tests on log-transformed microarray intensities to identify key biomarkers:
   - **MMP11 (Matrix Metalloproteinase 11):** Strongly upregulated in tumor samples.
   - **GAS7 (Growth Arrest Specific 7):** Significantly downregulated in tumor samples.
2. **Sequence Retrieval & Translation:** Automated extraction of full-length nucleotide sequences from NCBI Entrez and translated coding sequences (CDS) into protein sequences.
3. **Homology Search (BLASTp):** Queried the NCBI `nr` protein database to identify top homologous proteins across species ($E$-values, percentage identities, and functional domains).
4. **Global Sequence Alignment (Needleman-Wunsch):** Computed pairwise global alignments using the **Needleman-Wunsch algorithm** with the **BLOSUM62** substitution matrix to analyze amino acid conservation.
5. **Distance Matrix & Dimensionality Reduction (UMAP):** 
   - Constructed a true $100 \times 100$ pairwise global alignment score matrix for the top 100 homologous proteins.
   - Applied **UMAP (Uniform Manifold Approximation and Projection)** to project high-dimensional sequence similarities into 2D embedding space for unsupervised homology clustering.

---

## Key Results: UMAP Protein Sequence Clusters

The UMAP projection of pairwise alignment scores reveals distinct evolutionary and functional clusters among homologous proteins:

<p align="center">
  <img src="task6_dimred/umap_clusters.png" alt="UMAP Clusters of Protein Homologs" width="750"/>
</p>

---

## Tech Stack
- **Languages:** Python (Jupyter Notebook)
- **Libraries:** Biopython, UMAP-learn, SciPy, Pandas, NumPy, Matplotlib, Seaborn
- **Data Sources:** NCBI GEO (GSE109169), NCBI Entrez, NCBI BLASTp (`nr` database)