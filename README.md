<p align="center"><img src="docs/images/GeneDesk.png" width="88" height="88" alt="GeneDesk"></p>
<h1 align="center">GeneDesk</h1>
<p align="center"><strong>A gene-centric desktop workspace for experimental biologists</strong><br>
Connect expression data, genome annotations and experimental evidence across projects.<br>
Start with a spreadsheet. No coding or AI subscription required.</p>

<p align="center"><a href="README.zh-CN.md">中文介绍</a> · <a href="docs/中文使用手册.md">中文图文教程</a> · <a href="docs/English.md">English tutorial</a> · <a href="#ai">AI &amp; API setup</a></p>

<p align="center"><strong>Windows x64 · 1.2.1 Beta 1 · Feedback edition</strong><br>
<a href="https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-feedback/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Feedback-Setup.exe"><strong>Download installer</strong> (275 MB)</a> &nbsp; · &nbsp;
<a href="https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-feedback/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Feedback-Portable.zip"><strong>Download portable ZIP</strong> (278 MB)</a> &nbsp; · &nbsp;
<a href="https://github.com/meiyang12/GeneDesk/releases/tag/v1.2.1-beta.1-feedback">Release notes</a></p>

**[Give feedback · No sign-in](https://meiyang12.github.io/GeneDesk/feedback/)** · [Support & privacy](#feedback) · [Changelog](CHANGELOG.md)

[Gene dossier](#gene) · [Multi-omics](#links) · [Copilot](#copilot) · [Statistics](#statistics) · [Plot studio](#plots)

![Volcano plot with selected genes linked to the results table](docs/images/en/15-label.png)

*One study, three selected genes.* Follow **Demo0001** from the volcano plot to its individual samples and molecular links. All screenshots show GeneDesk running on synthetic data. The statistics example uses a separate continuous measurement.

<a id="gene"></a>
## 01 · Gene dossier

**Is the group difference consistent across samples?** Each dot is a sample; the bars show group means with standard deviations. Inspect the source table before interpreting a difference. These are raw counts, not a statistical test.

![Demo0001 expression, individual samples and the project evidence table](docs/images/en/gene.png)

<a id="links"></a>
## 02 · Multi-omics evidence

**What connects this gene to a transcript, protein or miRNA?** Select a link to see its evidence class, source file and row. Blue marks imported annotations; orange marks predictions. The nine example links illustrate how to read the map, not confirmed regulatory relationships.

![Molecular map showing annotation and prediction links with source row details](docs/images/en/multi.png)

<a id="copilot"></a>
## 03 · Research Copilot

**Ask about the gene you are looking at.** The side panel shows the active project, gene and a local result labeled **[R1]**. Compare its numbers with the chart beside it. This example runs without a cloud model. [Connect DeepSeek, Qwen or OpenAI](#ai) for optional interpretation.

![Local Copilot response alongside the same gene’s expression chart](docs/images/en/assistant.png)

<a id="statistics"></a>
## 04 · Experimental statistics

**Which groups differ?** A separate Excel example has eight independent measurements per group. Welch’s ANOVA tests the overall difference; Games–Howell compares pairs. Groups with no shared letter differ at adjusted P < 0.05. Sharing a letter does not establish equivalence.

![Welch’s ANOVA and Games–Howell results with individual observations, means, SD and comparison letters](docs/images/en/test-result.png)

<a id="plots"></a>
## 05 · Plot studio

**Keep the same selection when changing views.** The three genes marked on the volcano plot above are now shown across eight samples. Check the heatmap scale before comparing colors. Export the figure as SVG or PDF, or send it to a multi-panel layout.

![Heatmap of the three selected genes in the plot studio](docs/images/en/17-chosen.png)

<details>
<summary><strong>Explore more tools: import, analysis, provenance and experimental follow-up</strong></summary>

| Your question | What to open |
|---|---|
| Which files should I use? | **Project import** distinguishes raw counts, normalized expression and differential results. Review sample groups, units and possible duplicates before saving. |
| Which genes changed? | **Differential analysis** checks the design and sample quality, then runs PyDESeq2 on raw counts. Inspect the volcano plot and result table together to select candidates. |
| What else supports this gene? | **Gene dossier** brings together transcripts, expression, differential results and molecular associations across projects. Check which links come from annotation, experiments or prediction. |
| Can I check the result? | **Evidence records** connect results to source tables, row numbers, parameters and SHA-256 fingerprints. A file match verifies provenance, not biological validity. |
| How do I follow up? | **JBrowse 2, Primer3 and BLAST+** connect genome coordinates, primer design and specificity checks. Compare qPCR results with RNA-seq and export figures and reports. |

</details>

## Try a real workflow with synthetic data

[Download the practice table](https://raw.githubusercontent.com/meiyang12/GeneDesk/main/docs/examples/demo_counts.tsv) · [Follow the illustrated tutorial](docs/English.md)

Compare **Treated vs Control** with four samples per group. Of 1,000 input genes, 996 passed filtering. At adjusted P < 0.05, 127 met the statistical cutoff. Requiring an absolute log₂ fold change of at least 1 leaves **118 genes: 60 higher and 58 lower** in Treated. The four filtered genes are not evidence of no change.

| Check sample quality | Review the contrast and select genes |
|---|---|
| ![Quality control](docs/images/en/07-qc.png) | ![Differential analysis](docs/images/en/10-results.png) |

<a id="feedback"></a>
## Feedback & support

**New to GitHub?** Choose **Feedback** at the top right in GeneDesk or [open the one-minute survey](https://meiyang12.github.io/GeneDesk/feedback/). Only the feedback type is required. Use the web survey if your older build has no Feedback button.

1. Describe where you got stuck with a made-up example. Choose **Preview feedback**.
2. Review the text, choose **Open email draft** and send it in your mail app. For webmail, **Copy text** and email **1300029952@qq.com**.

For product improvement only. The GitHub Pages form prepares text locally. It does not submit answers automatically or attach projects or logs. Email reveals your sender address. Omit keys, personal details, sample names, research data, paths and raw logs.

Prefer a public conversation? [Report a bug, scientific concern or suggestion](https://github.com/meiyang12/GeneDesk/issues/new/choose) · [Ask the community](https://github.com/meiyang12/GeneDesk/discussions). Posting publicly requires GitHub.

<a id="ai"></a>
## Optional AI assistant · bring your own API key

Press **Alt+J** to open Copilot. Ask a question about the active project, gene or selection. Review the proposed dataset, comparison and thresholds before running the analysis locally. Model commentary is shown separately from the computed result.

> “Why do I see 127 significant genes but only 118 selected? Which cutoff changed the list?”

- **Local only** — no key needed. Use the analysis tools without sending a summary to a model.
- **Local + model** — choose **DeepSeek**, **Qwen** (Beijing or Singapore) or **OpenAI** to help interpret results. Check the proposed summary before approving a network request. Copilot does not send the raw expression matrix for interpretation.
- **DeepSeek-assisted import** — optionally review suggested tables and describe your experimental design in everyday language. Check the masked information before sharing, and confirm sample assignments before importing. This workflow is specific to DeepSeek.

**Windows setup:** Open **Settings & diagnostics → Models**. Choose the provider, check the model name and enter your own API key without the `Bearer` prefix. Select **Test connection → Connect & test**, then **Save & enable**. Testing alone does not save the key. In Copilot, choose **Local + model**.

Provider charges may apply, including for a connection test. Follow your lab’s data policy. Never paste keys into chat, screenshots or GitHub issues. Check model interpretations against the linked local results.

## Install and run

Choose **one** Windows download above. Install into an empty directory or extract the entire ZIP and open **GeneDesk.exe**. The Windows packages require WebView2 and Microsoft Visual C++ x64 v14 (14.44+). This beta is unsigned. Back up research data before upgrading.

On first launch, GeneDesk downloads missing BLAST+ 2.17.0 from NCBI (~143 MB) in the background. You can import tables while it runs. Pause, retry or import the [official archive](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/ncbi-blast-2.17.0+-x64-win64.tar.gz) without unpacking it. This download does not send project data.

## Verify · SHA-256

- Setup.exe: `22e75b66c3d5fba51f7f603989ae1bf95d7c14795c4a27b8beae2343a5206f75`
- Portable.zip: `1b6ff4cfad46de9e586cd2eaba6124d98365d2a8033bf7fe278bfb63a8fb91cd`

## Source and license

GeneDesk application code © Yang Mei · GPL-3.0-or-later. Both Windows packages include **Sources/GeneDesk-source.zip**, license texts and third-party notices. Third-party components retain their respective licenses. GitHub’s automatic “Source code” archives contain this documentation repository, not the application.
