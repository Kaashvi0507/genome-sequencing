# 📄 Paper 2: Cell2location maps fine-grained cell types in spatial transcriptomics
*   **Journal / Conference**: Nature Biotechnology (2022)
*   **DOI**: `10.1038/s41587-021-01139-4`
*   **Link**: [Nature Biotechnology](https://www.nature.com/articles/s41587-021-01139-4)

---

## 🔬 Literature Review Table

| Evaluation Field | Researcher Analysis |
| :--- | :--- |
| **Problem Addressed** <br>*(1-2 lines)* | The critical stage of every de novo genome assembler is identifying paths in assembly graphs that correspond to the reconstructed genomic sequences. The existing algorithmic methods struggle with this, primarily due to repetitive regions causing complex graph tangles, leading to fragmented assemblies.  |

| **Methodology & Approach** <br>*(2-3 lines)* | GNNome is a framework for path identification based on geometric deep learning that enables training models on assembly graphs without relying on existing assembly strategies. By leveraging only the symmetries inherent to the problem, GNNome reconstructed assemblies from PacBio HiFi reads with contiguity and quality comparable to those of the state-of-the-art tools across several species. With every new genome assembled telomere-to-telomere, the amount of reliable training data at the disposal increased.  |

| **Key Results & Findings** <br>*(2-3 lines)* | GNNome consistently and substantially outperformed HiCanu and Verkko in contiguity. On CHM13 chromosome 11, GNNome correctly resolved a centromeric tangle into one contig where hifiasm fragmented it into three. It beat hifiasm's NG50 by 25% and 3% when tested on human and M. musculus datasets.  |
| **Limitations Identified** <br>*(1-2 lines)* | The current work is limited to haploid genome assembly. So that can be extended. Other notable limitations were that it copied the errors from missing edges in the overlap phase |
| **Future Scope** <br>*(2-3 lines)* | GNNome is currently limited to the haploid genome assembky. It can be extended to diploid and polyploid genome assemblies as well.|
| **Project Relevance** <br>*(1-2 lines)* | Finding the correct path through an assembly graph is an essential step in genome assembly. This paper majorly studies that.  |
