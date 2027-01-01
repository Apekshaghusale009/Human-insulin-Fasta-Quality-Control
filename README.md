# Human-insulin-Fasta-Quality-Control
Python FASTA quality-control notebook for human insulin (P01308): checks sequence length, start residue, amino-acid composition, anomalies, approximate molecular weight, and exports CSV  File and PNG outputs.

Overview: A beginner bioinformatics QC workflow in Python that fetches and parses the human insulin FASTA sequence (P01308) to validate basic sequence integrity before downstream analysis.
Key Checks & Outputs: Verifies sequence length (110 residues), starting methionine (M), PASS status, cysteine count (6), and approximate molecular weight (noting cleavage and disulfide bonds are excluded), exporting insulin_qc.csv and insulin_aa_counts.png.
Stack: Python, Jupyter / Google Colab, FASTA parsing, data visualization, and CSV/PNG reporting.
