# Human Insulin (P01308) FASTA Quality Control

## Aim
Parse the human insulin FASTA sequence (P01308) in Python to perform basic sequence quality control, compute amino-acid composition and approximate molecular weight, and export summary reports and visualizations.

## Key Checks & Results
- Source Sequence: Human insulin (P01308_human_insulin.fasta) from UniProt
- Sequence Length: 110 residues
- Start Residue: Methionine (M)
- QC Flag: PASS
- Cysteine Count: 6 cysteines
- Molecular Weight: Approximate estimate (excludes post-translational cleavage and disulfide bond formation)

## Files Included
- human_insulin_fasta_qc.ipynb — Google Colab notebook containing the parsing, QC checks, and plotting code
- insulin_qc.csv — Exported CSV summary of the QC metrics
- insulin_aa_counts.png — Bar chart visualizing amino-acid counts

## Tools Used
- Python (Google Colab / Jupyter Notebook)
- FASTA parsing, data visualization, CSV/PNG reporting
