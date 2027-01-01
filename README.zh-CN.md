<p align="center"><img src="docs/images/GeneDesk.png" width="88" height="88" alt="GeneDesk"></p>
<h1 align="center">GeneDesk</h1>
<p align="center"><strong>面向实验研究人员，以基因为中心的多组学研究工作空间</strong><br>
从一张 Excel 表开始，把不同项目中的表达变化、基因组注释和实验依据放在一起看。<br>
无需编程，也不需要购买 AI 服务。</p>

<p align="center"><a href="README.md">English</a> · <a href="docs/中文使用手册.md">中文图文教程</a> · <a href="docs/English.md">英文教程</a> · <a href="#ai">大模型 API 配置</a></p>

<p align="center"><strong>Windows x64 · 1.2.1 Beta 1 · 公测反馈版</strong><br>
<a href="https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-feedback/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Feedback-Setup.exe"><strong>下载安装版</strong>（275 MB）</a> ·
<a href="https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-feedback/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Feedback-Portable.zip"><strong>下载免安装版</strong>（278 MB）</a> ·
<a href="https://github.com/meiyang12/GeneDesk/releases/tag/v1.2.1-beta.1-feedback">发布说明</a></p>

**[填写公测问卷 · 无需登录](https://meiyang12.github.io/GeneDesk/feedback/#zh)**　·　[反馈方式与隐私](#feedback)　·　[版本记录](CHANGELOG.md)

[基因档案](#gene) · [多组学关联](#links) · [科研助手](#copilot) · [实验统计](#statistics) · [绘图工作台](#plots)

![火山图选中的基因与结果表联动](docs/images/zh/15-label.png)

*同一项研究，三个候选基因。* 从火山图中的 **Demo0001** 出发，查看每个样本的表达和分子关联。所有画面均为 GeneDesk 使用合成数据运行的实拍截图。实验统计部分另用一组连续测量值。

<a id="gene"></a>
## 01 · 基因研究档案

**两组的差异在各个样本中是否一致？** 每个点代表一个样本，柱高表示组均值，误差线表示标准差。解读前可以直接核对来源表。图中展示的是原始计数，不能仅凭柱高判断差异是否显著。

![Demo0001 的表达、样本分布和项目证据表](docs/images/zh/gene.png)

<a id="links"></a>
## 02 · 多组学关联

**这个基因与哪些转录本、蛋白质或 miRNA 有关？依据是什么？** 点击连线对应的关系，可以核对证据类型、来源文件和行号。蓝色表示导入的注释，橙色表示计算预测。这里的九条示例关系用于演示读图，不代表已证实的调控作用。

![分子关联图中的注释、预测和原表行号](docs/images/zh/multi.png)

<a id="copilot"></a>
## 03 · 智能科研助手

**直接问正在看的基因。** 右栏显示当前项目、基因和编号为 **[R1]** 的本地计算结果，可以和左侧图表逐项核对。图中没有调用云端模型；需要辅助解读时，可[接入 DeepSeek、通义千问或 OpenAI](#ai)。

![助手在基因档案旁展示本地计算结果](docs/images/zh/assistant.png)

<a id="statistics"></a>
## 04 · 实验统计

**哪几组之间有差异？** 这份独立的 Excel 示例每组包含 8 个独立测量值。先用 Welch 方差分析检验总体差异，再用 Games–Howell 做两两比较。没有共同字母的两组在校正后 P < 0.05 水平上差异显著；共享字母不代表两组等效。

![Welch 方差分析、Games–Howell 比较、样本点、均值、标准差与显著性字母](docs/images/zh/test-result.png)

<a id="plots"></a>
## 05 · 绘图工作台

**换图时保留选中的基因。** 首页火山图标记的三个基因，现在可以在热图中对照八个样本的表达模式。读图时先核对色标与数据变换，再导出 SVG、PDF 或送入论文组图工作台。

![绘图工作台中三个候选基因的表达热图](docs/images/zh/17-chosen.png)

<details>
<summary><strong>查看更多工具：项目导入、差异分析、证据追溯与实验验证</strong></summary>

| 你想知道 | 在哪里看 |
|---|---|
| 交付文件夹里哪些表该用？ | **项目导入**区分原始计数、归一化表达量与差异结果，入库前核对分组、单位和疑似重复表。 |
| 哪些基因值得关注？ | **差异分析**先检查设计与样本质量，再用原始计数运行 PyDESeq2，结合火山图和差异表筛选候选基因。 |
| 其他实验也支持这个基因吗？ | **基因档案**按项目查看转录本、表达、差异统计和分子关联，区分注释、实验支持与计算预测。 |
| 这个结论能追溯吗？ | **证据记录**可核对来源表、原始行号、参数与 SHA-256 指纹。文件一致不等于生物学结论成立。 |
| 下一步怎么验证和汇报？ | 用 **JBrowse 2** 查看基因位置，结合 **Primer3 和 BLAST+** 设计引物、检查特异性，对照 qPCR 和 RNA-seq 结果，导出图表和研究报告。 |

</details>

## 第一次使用：跟着练习表做一遍

[下载合成计数表](https://raw.githubusercontent.com/meiyang12/GeneDesk/main/docs/examples/demo_counts.tsv) · [查看完整图文教程](docs/中文使用手册.md)

练习比较 **Treated 相对 Control**，每组 4 个样本。1,000 个基因中有 996 个通过过滤，127 个满足校正后 P < 0.05。再要求 log₂ 倍数变化的绝对值至少为 1，剩下 **118 个：上调 60 个，下调 58 个**。被过滤的 4 个不能据此判为没有变化。

| 先看样本质量 | 再核对比较方向并筛选基因 |
|---|---|
| ![质量控制](docs/images/zh/07-qc.png) | ![差异分析](docs/images/zh/10-results.png) |

<a id="feedback"></a>
## 反馈与帮助

**第一次使用？** 点软件右上角的 **反馈**，或[打开中文问卷](https://meiyang12.github.io/GeneDesk/feedback/#zh)。只需选反馈类型，其余问题可跳过。旧版没有此按钮，也能用网页问卷。

1. 用虚构示例描述哪一步卡住了，点击 **预览反馈**。
2. 核对内容，点击 **打开邮件草稿**，在邮箱里点发送。使用 QQ 等网页邮箱时，点 **复制正文**，发至 **1300029952@qq.com**。

问卷用于改进产品，不自动提交、不附带项目或日志。邮件会显示发件人地址。请勿提供密钥、个人信息、样本名、研究数据、路径或原始日志。网页由 GitHub Pages 托管，填写内容在本地生成。

愿意公开讨论？[报告故障、统计问题或建议](https://github.com/meiyang12/GeneDesk/issues/new/choose) · [提问与交流](https://github.com/meiyang12/GeneDesk/discussions)。公开发帖需要 GitHub 账号。

<a id="ai"></a>
## 智能科研助手与大模型 API（可选）

按 **Alt+J** 打开助手，围绕当前项目、基因或选区提问。先核对助手列出的数据、比较方向和阈值，确认后再在本机计算。模型解读与正式计算结果分开展示。

> 可以这样问：“为什么显著基因有 127 个，最后只选中了 118 个？是哪一个条件筛掉了这 9 个？”

- **仅本地计算**：不用密钥，不向模型发送结果摘要。
- **本地计算 + 模型解读**：支持 **DeepSeek、通义千问（北京或新加坡）、OpenAI**。联网前先核对将要发送的摘要。助手解读不发送原始表达矩阵。
- **DeepSeek 辅助导入**：可用日常语言描述实验设计，让模型协助整理交付表格。发送前核对脱敏信息，入库前确认样本对应关系。此流程目前专用 DeepSeek。

**Windows 配置方式**：打开 **设置与诊断 → 模型配置**，选择服务商，核对模型名称，填写自己的 API 密钥（不加 `Bearer` 前缀）。点击 **测试连接 → 确认联网测试**，成功后再点 **保存并启用**。仅测试不会保存密钥。回到助手，选择 **本地计算 + 模型解读**。

连接测试和模型调用可能产生费用。请遵守实验室数据管理规定，不要在对话、截图或公开反馈中附带密钥。模型解读需回到引用的本地结果核对。

## 安装与首次启动

两种包任选其一。安装到空目录，或完整解压 ZIP 后打开 **GeneDesk.exe**。需要 WebView2 与微软 VC++ x64 v14（14.44 及以上）。这是未签名测试版，升级前请备份研究数据。

首次启动会在后台从 NCBI 下载缺少的 BLAST+ 2.17.0（约 143 MB），此时可继续导表。支持暂停、重试，或直接导入[官方原包](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/ncbi-blast-2.17.0+-x64-win64.tar.gz)，无需解压。下载组件不会发送项目数据。

[核对安装包 SHA-256](README.md#verify--sha-256) · GeneDesk 自有代码 © Yang Mei，按 GPL-3.0-or-later 发布。两种包均含 **Sources/GeneDesk-source.zip**、许可文本及第三方声明。第三方组件各依其许可。GitHub 自动生成的 Source code 仅为文档仓库快照。
