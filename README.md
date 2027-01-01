# GeneDesk

**1.2.1 Beta 1 · Windows x64**　|　[中文使用手册](docs/中文使用手册.md)　·　[English tutorial](docs/English.md)　·　[Releases](https://github.com/meiyang12/GeneDesk/releases/tag/v1.2.1-beta.1-auto)

Start with a spreadsheet and follow a gene from raw counts to an exportable figure. No coding or AI account required.  
从一张计数表开始，核对样本、筛选差异基因、绘图并导出报告。无需编程或 AI 账号。

## Download · 下载

| Choose one / 二选一 | How to start / 使用方式 |
|---|---|
| [Windows Setup · 安装版 · 275 MB](https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-auto/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Setup.exe) | Install to an empty folder. 安装到空目录，打开 GeneDesk。 |
| [Portable ZIP · 免安装版 · 278 MB](https://github.com/meiyang12/GeneDesk/releases/download/v1.2.1-beta.1-auto/GeneDesk-1.2.1-beta.1-Windows-x64-GPL-External-Auto-Portable.zip) | Extract all files, then run GeneDesk.exe. 完整解压后打开 GeneDesk.exe。 |

Requires WebView2 and Microsoft Visual C++ x64 v14 (14.44+). Unsigned beta. Back up before upgrading.  
需已有 WebView2 与微软 VC++ x64 v14（14.44+）。测试版未签名，升级前请备份。不要下载 GitHub 自动生成的 Source code 作为安装包。

**First launch / 首次启动** — GeneDesk checks for BLAST+ 2.17.0 and automatically fetches missing files from NCBI (~143 MB). Use Pause, Retry or Import archive in the status bar. No project data is sent by this download.  
后台自动从 NCBI 准备 BLAST+，可直接开始导表。网络慢时，暂停并导入[官方原包](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/ncbi-blast-2.17.0+-x64-win64.tar.gz)。软件包本身不含 BLAST+ 程序。

## Try it · 跟着做

[Download synthetic counts / 下载合成练习表](https://raw.githubusercontent.com/meiyang12/GeneDesk/main/docs/examples/demo_counts.tsv) → [中文教程](docs/中文使用手册.md) · [English guide](docs/English.md)

![GeneDesk — three synthetic genes across eight samples](docs/images/en/17-chosen.png)

## Verify · SHA-256

- Setup.exe: `deee9bbd017656a1b1354166edc26ecad7253be2bc5d0f50e0862f59e5821546`
- Portable.zip: `e72870af511285f169ddc2f01e718f6628d52f681842f9b1d0d01b0628ce8490`

GeneDesk's own code © Yang Mei, GPL-3.0-or-later. Both distributions include the application source in `Sources/GeneDesk-source.zip`, licence texts and third-party notices. This repository hosts the tutorials; GitHub’s automatic source archives are snapshots of the documentation.  
自有源码随两种软件包提供，第三方组件各依其许可。请勿在公开 Issue 中附上私人数据、API Key 或未经检查的日志。
