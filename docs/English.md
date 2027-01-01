# GeneDesk 1.2.1 | Your first differential expression analysis

[Downloads](../README.md) · [中文](中文使用手册.md) · [Download the practice table](https://raw.githubusercontent.com/meiyang12/GeneDesk/main/docs/examples/demo_counts.tsv)

**Which genes changed after treatment?** Work through this question with eight synthetic samples. You will finish with a results table, a volcano plot, a three-gene heatmap and a report. You do not need programming experience, a genome assembly or an AI account. The screenshots show the actual application in isolated test projects. None of the Demo values are biological findings.

## 1. Install and launch

1. On Windows 10/11 x64, allow at least 3 GB of free space. Choose [Setup](https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-auto/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Setup.exe) **or** [Portable](https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-auto/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Portable.zip), not both. The automatically generated GitHub source archives are not installers.
2. For Setup, choose an empty folder and open GeneDesk from Start. For Portable, right-click the ZIP, choose **Extract All**, open the GeneDesk folder and double-click **GeneDesk.exe**. Never move the EXE away from its supporting files.
3. WebView2 and the Microsoft Visual C++ x64 v14 runtime (14.44 or later) must already be available. If prompted, use Microsoft’s official installers or ask your lab administrator. This beta is unsigned. Check the [file hashes](../README.md) and origin if blocked; do not disable protection. Back up existing work and avoid running two versions at once.
4. Wait for **New project**. Click **EN** in the top right. Already using GeneDesk? Open Import and check the destination before adding practice data.

![Start with an omics table](images/en/01-start.png)

## 2. Let BLAST+ install in the background

GeneDesk checks for BLAST+ and, if needed, downloads about 143 MB from NCBI. No experimental table is sent for this download. You can **continue directly to step 3**. The status bar shows progress and changes to **BLAST+ ready** after verification.

![BLAST+ ready on reopening](images/en/00-verified.png)

A dropped connection triggers retries. Choose **Pause** to stop temporarily and **Retry** to resume. If the server does not support resuming, the transfer starts again. For slow networks, download the [official Windows x64 archive](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/ncbi-blast-2.17.0+-x64-win64.tar.gz) on a connected computer. Do not unpack it. When paused or unavailable, click **Import archive** and choose that exact .tar.gz, not the GeneDesk ZIP. Until ready, a search that did not run is **not** a negative result.

![Import the original archive from the status bar](images/en/00-paused.png)

## 3. Start a project from a table

Use the download link above. If the file opens as plain text, save as demo_counts.tsv or choose Download raw file on the [file page](examples/demo_counts.tsv). Avoid spreadsheet conversions of gene identifiers.

| gene_id | Control_1 | Control_2 | Control_3 | Control_4 | Treated_1 | Treated_2 | Treated_3 | Treated_4 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Demo0001 | 307 | 412 | 468 | 532 | 2070 | 2207 | 1578 | 1664 |

For your own Excel workbook, use one header row, one unique gene ID per row and one unique sample per column. Avoid merged cells. Missing does not mean zero. Use raw integer counts. If you have TPM, FPKM or group averages, use descriptive plots and request raw counts for this analysis. **Rounding normalized values does not restore counts.**

1. Choose **Import omics tables**. Name the project Demo study and drop the file into the upload area or use **Choose files**.
2. Expand **Tables and units** or use the manual review option. Check the expression matrix, **Raw counts** and **Transcriptomics (RNA-seq)**. The 1,000-row practice file may trigger an excerpt warning. It is complete for this exercise. For a real study, verify that the file is not a Top 1000 list or a significant-only subset.

![Check the proposed unit and data layer](images/en/03-unit.png)

3. Enter “New project, 8 samples, 4 biological replicates per group. All samples are independent biological replicates.” Click **Review locally**. Check Control and Treated, each numbered 1–4. No DeepSeek call is needed.
4. Choose **All biological replicates** when prompted. This example assumes one batch and eight independent samples. Four measurements of one individual would not be four independent samples. Matching suffixes alone do not establish pairing.

![Check the sample assignments](images/en/04-design.png)

5. Scroll down to **Confirm import**. If there is an unsent edit, apply the correction locally or clear the draft. On **Datasets & sources**, check that demo_counts is listed with the raw count unit.

![The imported matrix in the project](images/en/06-project.png)

## 4. Check the design before testing

Open **Quality checks**. A table-only project cannot show genomic coordinates without a reference, but it can compare matching IDs. Return to **Datasets & sources** and click **Differential analysis** under the matrix name.

![Project-level checks](images/en/07-qc.png)

Choose **Independent groups**. Set Control as the reference and Treated as the treatment. The right side must show **Treated / Control**, with four columns per group. Record actual batch IDs if available. If every control was sequenced in one batch and every treated sample in another, the effects cannot be separated from this table. Do not confirm independence for paired samples, repeated measurements or interaction questions.

![Verify the order and sample counts](images/en/08-de.png)

Confirm the counts and sample identities, then click **Next: review sample quality**. Each dot in the PCA represents a sample; the numbers refer to the table below. The heatmap shows overall sample similarity. If a replicate lies far from its group, check labels, sequencing quality and lab records. Never remove a sample merely to improve separation. Clustering is not a significance test.

![Review sample positions and correlations](images/en/09-preview.png)

After reviewing the warnings, check the review box and run the analysis. No batch IDs were supplied, so this exercise fits group only. The results warn that the parametric trend was unavailable and PyDESeq2 used a mean fit. Retain this warning; do not describe it as an R local fit.

## 5. Interpret the results

![Read the results from left to right](images/en/10-results.png)

First check the contrast at the top. Of 1,000 input rows, 996 passed filtering and had adjusted P values. **127** met adjusted P < 0.05. Adding |log₂FC| ≥ 1 left **118: 60 up and 58 down**. The other nine missed the magnitude cutoff. The four filtered rows are not evidence of unchanged expression.

- log₂FC gives direction and magnitude. +1 means twice the reference, −1 means half. Demo0001 has log₂FC +2.129, so its estimated expression is about 4.37 times the control, not 2.129 times.
- Adjusted P accounts for multiple tests. It is not the probability that a finding is true. Do not replace missing values with zero. These thresholds are for practice, not universal rules.
- Click **Filter results → Meets cutoffs** and find Demo0001. Scroll right to check normalized counts across replicates. Use **Rank candidates** to review consistency. A candidate is not a demonstrated mechanism.

![Review individual genes and replicates](images/en/11-table.png)

## 6. Make two figures

1. Click **Open Plot studio → Volcano**. Check 0.05 and 1 in the Inspector. Each dot is a gene. Red on the right means higher in Treated, blue on the left means lower. Higher dots have smaller adjusted P values. Gray means the joint rule was not met, not proof of no effect.
2. Under **Labels & selection**, paste `Demo0001,Demo0002,Demo0062` and click **Select**. Check that three genes are selected. You can also drag across points and hold Shift to add more.

![Select three genes](images/en/15-label.png)

3. Keep the selection and switch to **Heatmap**. Choose **Row z-score** and **Sample**. Demo0001 and Demo0002 are relatively high in treated samples, whereas Demo0062 shows the opposite pattern. Each row has its own scale. Do not compare absolute expression between genes by the shade of red.

![Compare the three rows across eight samples](images/en/17-chosen.png)

## 7. Save work and share files

Return to Volcano. Clear the selection for an unlabelled overview and check the number of plotted rows. Click **Preview** to review size, text and legends. Pick SVG for editing, PDF for print review or ZIP for supporting materials, then **Export**. To continue editing later, also choose **Save to project** and reopen from **Results**. Exporting a file does not save the figure to the project.

![Preview before exporting](images/en/13-export.png)

Return to **Differential analysis → Quality control**. Export HTML for review and CSV or TSV for the full table, not just the 118 hits. QC JSON records diagnostic details. The SVG button next to it exports the QC figure, not the volcano plot. **Save & use as project source** changes the differential results used in gene records; you do not have to change sources to export a report.

**Before sending:** reopen the report, table and figures. Verify the project, group order, sample counts, cutoffs and numbers up and down. Keep the original matrix, sample sheet and analysis JSON together. Never put unpublished results in a public repository.

> Practice summary: PyDESeq2 0.5.4 was used for two independent groups (four samples each), fitting group only with a mean dispersion trend. At adjusted P < 0.05 and |log₂FC| ≥ 1, 118 genes met the criteria, 60 higher and 58 lower in Treated. Batch information was unavailable. These are synthetic training results.

[Downloads](../README.md) · [中文](中文使用手册.md)
