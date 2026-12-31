<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Daily IT News — 日次IT・セキュリティニュースダイジェストアーカイブ

**Daily IT News** は、韓国語の**日次ITニュース、AIニュース、セキュリティニュース**を日付ごとにまとめた Markdown アーカイブです（데일리 IT 뉴스 · IT·보안 뉴스 아카이브）。各号は、要点、その話題が重要な理由、注視すべき点を、一次情報へのリンクとともに記録します。その後、**GitHub Actions** ワークフローがオフラインの **Argos Translate** で各韓国語号の英語版を公開します。

このワークフローは、すでにリポジトリにある号を翻訳します。ニュースの収集、クロール、執筆は行いません。

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## ニュースを読む

- [韓国語アーカイブ](news/) — KST の日付ごとに 1 ファイル、`news/YYYY-MM-DD.md`
- [英語版](news/en/README.md) — 同じ日付、`news/en/YYYY-MM-DD.md`、新しい順に掲載
- [翻訳ワークフローの実行履歴](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

英語版は、その日の韓国語の選定記事を翻訳したものであり、別途まとめた国際ニュースではありません。多くの英語号は機械翻訳であり、すべてが専門的な編集を経ているわけではありません。固有名詞、技術用語、セキュリティ上の助言は誤っている可能性があるため、報道に基づいて行動する前に、リンク先の一次情報を確認してください。

## 英語版の公開方法

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml) は、`main` に `news/*.md`、`scripts/translate_news.py`、またはワークフローファイルを変更する push があると、Python 3.11 とともに `ubuntu-latest` で実行されます。**workflow_dispatch** でも開始できます。スケジュールされたトリガーはありません。

1. `argostranslate==1.11.0`、`stanza==1.10.1`、`torch==2.15.0` をインストールします。
2. `python scripts/translate_news.py` を実行します。欠けている英語版は作成されます。既存の英語ファイルは、`source-sha256` マーカーがあり、韓国語ソースのハッシュが変わった場合にのみ再生成されます。そのマーカーがない英語ファイルは手編集済みとみなし、そのまま残します。
3. `python -m unittest discover -s tests -v`、`python scripts/check_news.py`、`git diff --check` で検証します。
4. `news/` が変わっていれば、`github-actions[bot]` が `Publish English translations of daily IT news` というメッセージでコミットし、`main` に push します。

翻訳は Markdown リンク、URL、インラインコード、コードフェンス、CVE および GHSA ID、バージョン番号を保持します。小さな用語集が、`한눈에 보는 핵심 요약` のような繰り返し出てくる見出しを `At a Glance` に対応させます。生成された各英語ファイルは、韓国語ソースのハッシュと、自動翻訳である旨の注記から始まります。英語版がある場合、韓国語ファイルにはその英語版へのリンクが付きます。

`scripts/check_news.py` は、英語版がない、韓国語ファイルの出典 URL が欠けている、言語リンクが誤っている、または `###` 見出しの数が異なる場合に失敗します。

## クイックスタート

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

特定の日付だけを翻訳する:

```bash
python scripts/translate_news.py --date 2026-12-27
```

最初の翻訳実行では、韓国語から英語への Argos モデルがまだインストールされていなければ、そのモデルをダウンロードします。単体テストは偽の翻訳器を使うため、そのモデルは不要です。

## 設定

別個の設定ファイルはありません。動作はワークフローとスクリプトで定義されます。

| 設定 | 値 |
| --- | --- |
| トリガー | `news/*.md`、`scripts/translate_news.py`、`.github/workflows/translate-news.yml` に対する `main` への push。手動の `workflow_dispatch` |
| ランナー | `ubuntu-latest`、Python 3.11、タイムアウト 50 分 |
| パッケージ | `argostranslate==1.11.0`、`stanza==1.10.1`、`torch==2.15.0` |
| 正とする原文 | 韓国語ファイル `news/YYYY-MM-DD.md` |
| 出力 | `news/en/YYYY-MM-DD.md` および索引 `news/en/README.md` |
| 再生成 | `<!-- source-sha256: ... -->` マーカーが韓国語ソースと一致しなくなった英語ファイルのみ |
| 権限 | `contents: write` |

## 文書形式

1 日分の韓国語号には、おおむね次が含まれます。

1. 基準時刻と調査範囲（KST）
2. 一目で分かる要約（`한눈에 보는 핵심 요약`）
3. IT の話題（`IT 이슈`）
4. セキュリティの話題（`보안 이슈`）
5. 各話題の要点、重要な理由、対応または監視のメモ
6. 一次情報（`출처`）

企業が発表した数値や日程は、可能な範囲で独立に確認された事実と分けて記載します。出典リンクは各 Markdown ファイル内にあります。

## リポジトリ構成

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

日付は `news/YYYY-MM-DD.md` または `news/en/YYYY-MM-DD.md` で見つけます。例: `news/2026-12-27.md` および `news/en/2026-12-27.md`。
