# Genomic Sequence Analysis of *M. africanum* Clinical Isolates from Ghana

## Overview
*Mycobacterium africanum* accounts for approximately 20% of TB cases in Ghana 
and up to 40-50% in some other West African countries, yet it remains less 
studied than *M. tuberculosis*. Understanding the genetic diversity of local 
clinical isolates matters for drug resistance surveillance; particularly in 
the rpoB gene, where mutations drive resistance to rifampicin, a first-line 
TB drug.

This project uses Python and Biopython to analyze rpoB and hsp65 gene sequences 
from *M. africanum* isolates collected from Ghanaian TB patients. The sequences 
were first characterized using NCBI BLAST, then explored programmatically to 
calculate GC content, check data quality, and quantify inter-strain genetic 
differences.

## Data Source
- 4 partial gene sequences from NCBI GenBank (accessions FJ617583-FJ617586): 3 rpoB and 1 hsp65
- Organism: *Mycobacterium tuberculosis* variant africanum
- Source: Human sputum samples, Ghana
- Reference: Goncalves Vasconcellos et al., distinct genotypic profiles of 
  *M. africanum* clades causing tuberculosis in Ghana

## Tools Used
- Python 3.13
- Biopython (SeqIO, SeqUtils)
- Matplotlib
- Jupyter Notebook
- NCBI BLAST (sequence characterization)

## Analysis
The notebook covers:
1. Loading and verifying FASTA sequences
2. GC content calculation and visualization
3. Sequence quality check (ambiguous base count)
4. Pairwise SNP comparison between Ghanaian strains
5. Heatmap visualization of inter-strain differences

## Key Findings
- All sequences have GC content between 62-64%, consistent with the known 
  high-GC signature of the *M. tuberculosis* complex
- No ambiguous bases found; all four sequences are clean and suitable 
  for analysis
- Two SNP positions identified at positions 166 and 280 across the three 
  rpoB strains
- One SNP identified in the hsp65 sequence (FJ617583) at position 396 (G to C), found by BLAST
- FJ617585 and FJ617584 are the most divergent pair (2 SNPs apart), while 
  FJ617586 sits between them with 1 SNP difference from each
- Among these three rpoB sequences there are different variants: one matches global sequences exactly and the others carry one or both SNPs. Three short partial sequences from one study cannot show how these variants are distributed in Ghana. The SNP positions are positions within the partial sequences, so they have not yet been mapped to rpoB codons to check whether they fall in the rifampicin resistance-determining region (codons 426 to 452). This is the next step.

## How to Run
1. Clone this repository
2. Install dependencies: pip install biopython matplotlib
3. Open ghana_tb_sequences_analysis.ipynb in Jupyter
4. Run all cells in order

## References
- Asante-Poku A, Yeboah-Manu D, Otchere ID, Aboagye SY, Stucki D, 
  Hattendorf J, et al. (2015) *Mycobacterium africanum* Is Associated with 
  Patient Ethnicity in Ghana. PLoS Negl Trop Dis 9(1): e3370. 
  https://doi.org/10.1371/journal.pntd.0003370
- Goncalves Vasconcellos SE et al. Distinct genotypic profiles of the two 
  major clades of *Mycobacterium africanum* causing tuberculosis in Ghana. 
  Submitted 2009. NCBI GenBank accessions FJ617583-FJ617586.

