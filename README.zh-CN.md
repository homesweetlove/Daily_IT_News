<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Daily IT News — 每日 IT 与安全新闻摘要存档

**Daily IT News** 是一份按日期整理的 Markdown 存档，收录韩语**每日 IT 新闻、AI 新闻和安全新闻**（데일리 IT 뉴스 · IT·보안 뉴스 아카이브）。每一期记录关键事实、该事件为何重要以及需要关注的事项，并附上原始来源链接。随后，**GitHub Actions** 工作流使用离线的 **Argos Translate** 为每一期韩语内容发布英文版。

该工作流翻译的是仓库中已有的各期内容。它不会收集、爬取或撰写新闻。

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## 阅读新闻

- [韩语存档](news/) — 每个 KST 日期一个文件，`news/YYYY-MM-DD.md`
- [英文版](news/en/README.md) — 相同日期，`news/en/YYYY-MM-DD.md`，按从新到旧排列
- [翻译工作流运行记录](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

英文版是对当天韩语精选内容的翻译，不是另行汇编的国际新闻。许多英文期次为机器翻译，并非全部经过专业编辑。人名、技术术语和安全建议可能有误，因此在依据报道采取行动之前，请核对所链接的原始来源。

## 英文版如何发布

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

当 `main` 收到更改 `news/*.md`、`scripts/translate_news.py` 或工作流文件的推送时，[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml) 会在 `ubuntu-latest` 上以 Python 3.11 运行。也可以通过 **workflow_dispatch** 启动。没有定时触发器。

1. 安装 `argostranslate==1.11.0`、`stanza==1.10.1` 和 `torch==2.15.0`。
2. 运行 `python scripts/translate_news.py`。缺失的英文版会被创建。已有英文文件仅在带有 `source-sha256` 标记且韩语源文件哈希已变化时才会重新生成。没有该标记的英文文件视为经过人工编辑，保持不动。
3. 使用 `python -m unittest discover -s tests -v`、`python scripts/check_news.py` 和 `git diff --check` 进行校验。
4. 如果 `news/` 有变更，则以 `github-actions[bot]` 身份、使用提交说明 `Publish English translations of daily IT news` 提交并推送到 `main`。

翻译会保留 Markdown 链接、URL、行内代码、代码围栏、CVE 与 GHSA ID 以及版本号。一份小型术语表将反复出现的标题（例如 `한눈에 보는 핵심 요약`）对应为 `At a Glance`。每个生成的英文文件都以韩语源文件哈希以及说明其为自动翻译的注释开头。当英文版存在时，韩语文件会加上指向该英文版的链接。

如果缺少英文版、韩语文件中的来源 URL 缺失、语言链接不正确，或 `###` 标题数量不一致，`scripts/check_news.py` 会失败。

## 快速开始

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

翻译单个日期：

```bash
python scripts/translate_news.py --date 2026-12-27
```

首次翻译运行时，如果尚未安装韩语到英语的 Argos 模型，则会下载该模型。单元测试使用模拟翻译器，不需要该模型。

## 配置

没有单独的配置文件。行为由工作流和脚本定义。

| 设置 | 值 |
| --- | --- |
| 触发条件 | 针对 `news/*.md`、`scripts/translate_news.py`、`.github/workflows/translate-news.yml` 向 `main` 推送；手动 `workflow_dispatch` |
| 运行器 | `ubuntu-latest`，Python 3.11，超时 50 分钟 |
| 软件包 | `argostranslate==1.11.0`、`stanza==1.10.1`、`torch==2.15.0` |
| 事实来源 | 韩语文件 `news/YYYY-MM-DD.md` |
| 输出 | `news/en/YYYY-MM-DD.md` 以及索引 `news/en/README.md` |
| 重新生成 | 仅当英文文件的 `<!-- source-sha256: ... -->` 标记不再与韩语源文件匹配时 |
| 权限 | `contents: write` |

## 文档格式

每日韩语一期通常包括：

1. 参考时间与调研范围（KST）
2. 一目了然的摘要（`한눈에 보는 핵심 요약`）
3. IT 议题（`IT 이슈`）
4. 安全议题（`보안 이슈`）
5. 每个议题的要点、为何重要，以及应对或观察说明
6. 原始来源（`출처`）

企业公布的数字和日程会尽可能与独立核实的事实分开。来源链接写在每个 Markdown 文件中。

## 仓库结构

```text
Daily_IT_News/
├── .github/workflows/translate-news.yml
├── news/
│   ├── YYYY-MM-DD.md
│   └── en/
│       ├── README.md
│       └── YYYY-MM-DD.md
├── scripts/
│   ├── translate_news.py
│   └── check_news.py
├── tests/
│   └── test_translate_news.py
├── README.md
└── README.ko.md
```

可通过 `news/YYYY-MM-DD.md` 或 `news/en/YYYY-MM-DD.md` 查找某一天。例如：`news/2026-12-27.md` 和 `news/en/2026-12-27.md`。
