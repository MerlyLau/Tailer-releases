# Logpad

Lightweight log editing & analysis.

**Official website: [https://logpad.tech](https://logpad.tech)**

This repository publishes desktop installers only. It does not contain source code. For the latest product information, use the official site.

Current version: **0.1.2**

## Download

Get installers from [Releases](https://github.com/MerlyLau/Logpad-releases/releases), or from [https://logpad.tech](https://logpad.tech).

### Windows

Recommended installer (x64):

- [Logpad 0.1.2 setup.exe](https://github.com/MerlyLau/Logpad-releases/releases/download/v0.1.2/Logpad_0.1.2_x64-setup.exe)

### Ubuntu

.deb is for Ubuntu 22.04 and newer (amd64). Snap covers Ubuntu 20.04 and newer.

- [Logpad 0.1.2 .deb](https://github.com/MerlyLau/Logpad-releases/releases/download/v0.1.2/Logpad_0.1.2_amd64.deb)
- [Logpad 0.1.2 Snap](https://github.com/MerlyLau/Logpad-releases/releases/download/v0.1.2/logpad_0.1.2_amd64.snap)

Install .deb:

```bash
sudo apt install ./Logpad_0.1.2_amd64.deb
```

Uninstall .deb:

```bash
sudo apt remove logpad
```

Install Snap:

```bash
sudo snap install --dangerous ./logpad_0.1.2_amd64.snap
```

Update Snap:

```bash
sudo snap refresh --amend ./logpad_0.1.2_amd64.snap
```

Uninstall Snap:

```bash
sudo snap remove logpad
```

## What is Logpad

Logpad is a lightweight desktop editor for logs and plain text, available on Windows and Ubuntu. It supports large files, multiple encodings and tabs, with a small footprint that suits keeping it running on a laptop.

Unlike an ordinary notepad, Logpad supports saved search templates and log TAG rules: templates store frequently used keywords for instant reuse, while TAG rules mark key log lines and can filter search results down to matching lines only. Both can be kept on your machine with no login required, or uploaded to the cloud — sign in with the same account on another Windows / Ubuntu device and all your templates and TAG rules sync automatically.

Logpad is built for log triage with an “open, search, jump” flow: search every opened file at once, see results grouped by file, and double-click an entry to jump straight to its line. Filter results by time window, requestId / traceId or log level, and hop quickly between WARN, ERROR and other exception levels.

### What you can do

- Multi-file batch search: search all opened files at once; results grouped by file, double-click jumps to the target line.
- Narrow logs by request trail: use time windows and requestId / traceId to pull one complete call chain out of massive logs.
- Log level highlighting & quick jumps: WARN and ERROR lines are auto-colored — no more manual line-by-line scanning.
- Markdown editing & preview: edit .md source directly and toggle a preview to see rendered headings, lists and links.
- Search templates: save frequent queries like “Exception” or “timeout” and fill the search box in one click; store locally or sync across devices via the cloud.
- Custom TAG rules: color your own keywords and show only matching lines in results; keep rules local or sync them with your account.
- Two-file compare: put two opened files side by side to diff logs before/after a release or across servers.

Logpad is made for backend developers, ops and technical support teams — a capable replacement for the classic notepad way of reading logs. It keeps notepad’s simple open / edit / save habits while upgrading search, analysis and comparison. It ships with Chinese and English UIs plus light and dark themes, so it looks comfortable and fits any preference.

---

## 中文

轻量日志编辑与分析。

**官网（官方渠道）：[https://logpad.tech](https://logpad.tech)**

本仓库只发布桌面安装包，不含源代码。下载与产品说明以官网为准。

当前版本：**0.1.2**

### 下载

安装包见本仓库 [Releases](https://github.com/MerlyLau/Logpad-releases/releases)。也可从官网下载：[https://logpad.tech](https://logpad.tech)

**Windows** — 推荐安装程序（x64）：

- [Logpad 0.1.2 setup.exe](https://github.com/MerlyLau/Logpad-releases/releases/download/v0.1.2/Logpad_0.1.2_x64-setup.exe)

**Ubuntu** — .deb 适用于 Ubuntu 22.04 及更新版本（amd64）。Snap 适用于 Ubuntu 20.04 及更新版本。

- [Logpad 0.1.2 .deb](https://github.com/MerlyLau/Logpad-releases/releases/download/v0.1.2/Logpad_0.1.2_amd64.deb)
- [Logpad 0.1.2 Snap](https://github.com/MerlyLau/Logpad-releases/releases/download/v0.1.2/logpad_0.1.2_amd64.snap)

### 什么是 Logpad

Logpad 是一款面向日志与纯文本的轻量桌面编辑器，支持 Windows 和 Ubuntu。支持大文件、多编码、多标签，资源占用低，适合在笔记本上常驻使用。

和普通记事本不同，Logpad 支持保存搜索模板与日志 TAG 规则：模板用于存储常用检索关键词，双击即可快速复用搜索；TAG 用于标记关键日志行，还能在搜索结果中只筛选命中行。两者都可以保存在本机，无需登录；也可上传云端，在另一台 Windows / Ubuntu 设备登录同一账号，自动同步全部模板与 TAG 规则。

Logpad 适合日志排障，「打开即搜、搜完即跳」：可一次性检索多个已打开文件，搜索结果列表按文件分组，双击条目直接跳转对应代码行。支持通过时间窗口、requestId / traceId、日志级别做结果过滤，还能在 WARN、ERROR 等异常日志级别之间快速跳转。

**你可以用它做什么**

- 多文件批量搜索：同时检索多个打开的文件，结果按文件分组，双击直接跳转到目标行。
- 按请求链路收窄日志：利用时间窗、requestId / traceId，从海量日志中提取单次完整调用链路。
- 日志级别高亮与快速跳转：WARN、ERROR 自动着色，无需手动逐行扫描日志。
- Markdown 编辑预览：直接编辑 .md 源码，可一键切换预览模式查看标题、列表、链接的渲染效果。
- 搜索模板：保存「Exception」「timeout」这类常用检索条件，一键填入搜索框；支持本地存储或云端跨设备同步。
- TAG 自定义规则：自定义关键字着色，搜索结果仅展示匹配行；规则可本地保存，也可随账号云端同步。
- 双文件对比：并排对比两个打开文件，用于比对版本发布前后、不同服务器的日志差异。

Logpad 适配后端开发、运维、技术支持等技术人员，完美替代传统记事本的日志查看方式。在保留记事本简洁的打开、编辑、保存操作习惯的基础上，全面升级日志检索、分析、比对能力。软件适配多场景使用需求，支持中英文双语界面，同时配备浅色、深色两套主题，观感舒适且适配不同使用偏好。
