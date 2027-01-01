<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Daily IT News — Daily IT & Security News Digest Archive

**Daily IT News** is a date-based Markdown archive of Korean **daily IT news, AI news, and security news** (데일리 IT 뉴스 · IT·보안 뉴스 아카이브). Each issue records key facts, why the story matters, and what to watch, with links to the original sources. A **GitHub Actions** workflow then publishes an English edition of each Korean issue with offline **Argos Translate**.

The workflow translates issues that are already in the repository. It does not collect, crawl, or write the news.

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## Read the news

- [Korean archive](news/) — one file per KST date, `news/YYYY-MM-DD.md`
- [English editions](news/en/README.md) — same dates, `news/en/YYYY-MM-DD.md`, listed newest first
- [Translation workflow runs](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

The English edition is a translation of that day's Korean selection, not a separate international roundup. Many English issues are machine-translated and have not all been professionally edited. Names, technical terms, and security advice can be wrong, so check the linked primary sources before acting on a report.

## How the English editions are published

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml) runs on `ubuntu-latest` with Python 3.11 when `main` receives a push that changes `news/*.md`, `scripts/translate_news.py`, or the workflow file. It can also be started with **workflow_dispatch**. There is no scheduled trigger.

1. Install `argostranslate==1.11.0`, `stanza==1.10.1`, and `torch==2.15.0`.
2. Run `python scripts/translate_news.py`. Missing English editions are created. An existing English file is regenerated only when it has a `source-sha256` marker and the Korean source hash changed. English files without that marker are treated as hand-edited and left alone.
3. Verify with `python -m unittest discover -s tests -v`, `python scripts/check_news.py`, and `git diff --check`.
4. If `news/` changed, commit as `github-actions[bot]` with the message `Publish English translations of daily IT news` and push to `main`.

Translation keeps Markdown links, URLs, inline code, code fences, CVE and GHSA IDs, and version numbers. A small glossary maps recurring headings such as `한눈에 보는 핵심 요약` to `At a Glance`. Each generated English file starts with the Korean source hash and a note that it was translated automatically. When an English edition exists, the Korean file gets a link to it.

`scripts/check_news.py` fails if an English edition is missing, a source URL from the Korean file is absent, the language links are wrong, or the `###` heading counts differ.

## Quickstart

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

Translate a single date:

```bash
python scripts/translate_news.py --date 2026-12-27
```

The first translation run downloads the Korean-to-English Argos model if it is not already installed. The unit tests use a fake translator and do not need that model.

## Configuration

There is no separate config file. Behavior is defined by the workflow and the scripts.

| Setting | Value |
| --- | --- |
| Triggers | Push to `main` for `news/*.md`, `scripts/translate_news.py`, `.github/workflows/translate-news.yml`; manual `workflow_dispatch` |
| Runner | `ubuntu-latest`, Python 3.11, 50 minute timeout |
| Packages | `argostranslate==1.11.0`, `stanza==1.10.1`, `torch==2.15.0` |
| Source of truth | Korean files `news/YYYY-MM-DD.md` |
| Output | `news/en/YYYY-MM-DD.md` and the index `news/en/README.md` |
| Regeneration | Only English files whose `<!-- source-sha256: ... -->` marker no longer matches the Korean source |
| Permissions | `contents: write` |

## Document format

A daily Korean issue generally includes:

1. Reference time and research window (KST)
2. At-a-glance summary (`한눈에 보는 핵심 요약`)
3. IT issues (`IT 이슈`)
4. Security issues (`보안 이슈`)
5. Key points, why it matters, and response or monitoring notes for each issue
6. Original sources (`출처`)

Company-announced figures and schedules are separated from independently confirmed facts where possible. Source links live inside each Markdown file.

## Repository structure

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

Find a date with `news/YYYY-MM-DD.md` or `news/en/YYYY-MM-DD.md`. Example: `news/2026-12-27.md` and `news/en/2026-12-27.md`.
