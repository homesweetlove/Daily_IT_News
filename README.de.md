<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# Daily IT News — Tägliches Archiv der IT- und Sicherheitsnachrichten

**Daily IT News** ist ein nach Datum geordnetes Markdown-Archiv koreanischer **täglicher IT-Nachrichten, KI-Nachrichten und Sicherheitsnachrichten** (데일리 IT 뉴스 · IT·보안 뉴스 아카이브). Jede Ausgabe hält die zentralen Fakten, warum die Meldung wichtig ist und worauf zu achten ist, zusammen mit Links zu den Originalquellen fest. Anschließend veröffentlicht ein **GitHub Actions**-Workflow mit dem Offline-Werkzeug **Argos Translate** eine englische Ausgabe jeder koreanischen Ausgabe.

Der Workflow übersetzt Ausgaben, die bereits im Repository liegen. Er sammelt, crawlt oder schreibt die Nachrichten nicht.

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## Die Nachrichten lesen

- [Koreanisches Archiv](news/) — eine Datei pro KST-Datum, `news/YYYY-MM-DD.md`
- [Englische Ausgaben](news/en/README.md) — dieselben Daten, `news/en/YYYY-MM-DD.md`, neueste zuerst
- [Läufe des Übersetzungsworkflows](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

Die englische Ausgabe ist eine Übersetzung der koreanischen Auswahl dieses Tages, keine gesonderte internationale Übersicht. Viele englische Ausgaben sind maschinell übersetzt und nicht alle wurden fachlich redigiert. Namen, Fachbegriffe und Sicherheitshinweise können falsch sein; prüfen Sie daher die verlinkten Primärquellen, bevor Sie aufgrund eines Berichts handeln.

## Wie die englischen Ausgaben veröffentlicht werden

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml) läuft auf `ubuntu-latest` mit Python 3.11, wenn `main` einen Push erhält, der `news/*.md`, `scripts/translate_news.py` oder die Workflow-Datei ändert. Er kann auch mit **workflow_dispatch** gestartet werden. Es gibt keinen zeitgesteuerten Auslöser.

1. `argostranslate==1.11.0`, `stanza==1.10.1` und `torch==2.15.0` installieren.
2. `python scripts/translate_news.py` ausführen. Fehlende englische Ausgaben werden erstellt. Eine vorhandene englische Datei wird nur neu erzeugt, wenn sie eine `source-sha256`-Markierung hat und sich der Hash der koreanischen Quelle geändert hat. Englische Dateien ohne diese Markierung gelten als von Hand bearbeitet und bleiben unverändert.
3. Mit `python -m unittest discover -s tests -v`, `python scripts/check_news.py` und `git diff --check` prüfen.
4. Wenn sich `news/` geändert hat, als `github-actions[bot]` mit der Nachricht `Publish English translations of daily IT news` committen und nach `main` pushen.

Die Übersetzung behält Markdown-Links, URLs, Inline-Code, Codezäune, CVE- und GHSA-IDs sowie Versionsnummern bei. Ein kleines Glossar ordnet wiederkehrende Überschriften wie `한눈에 보는 핵심 요약` `At a Glance` zu. Jede erzeugte englische Datei beginnt mit dem Hash der koreanischen Quelle und einem Hinweis, dass sie automatisch übersetzt wurde. Wenn eine englische Ausgabe existiert, erhält die koreanische Datei einen Link darauf.

`scripts/check_news.py` schlägt fehl, wenn eine englische Ausgabe fehlt, eine Quell-URL aus der koreanischen Datei fehlt, die Sprachlinks falsch sind oder die Anzahl der `###`-Überschriften abweicht.

## Schnellstart

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

Ein einzelnes Datum übersetzen:

```bash
python scripts/translate_news.py --date 2026-12-27
```

Der erste Übersetzungslauf lädt das Argos-Modell von Koreanisch nach Englisch herunter, falls es noch nicht installiert ist. Die Unit-Tests verwenden einen Platzhalter-Übersetzer und benötigen dieses Modell nicht.

## Konfiguration

Es gibt keine separate Konfigurationsdatei. Das Verhalten wird durch den Workflow und die Skripte festgelegt.

| Einstellung | Wert |
| --- | --- |
| Auslöser | Push nach `main` für `news/*.md`, `scripts/translate_news.py`, `.github/workflows/translate-news.yml`; manuelles `workflow_dispatch` |
| Runner | `ubuntu-latest`, Python 3.11, Zeitlimit 50 Minuten |
| Pakete | `argostranslate==1.11.0`, `stanza==1.10.1`, `torch==2.15.0` |
| Maßgebliche Quelle | Koreanische Dateien `news/YYYY-MM-DD.md` |
| Ausgabe | `news/en/YYYY-MM-DD.md` und der Index `news/en/README.md` |
| Neuerzeugung | Nur englische Dateien, deren Markierung `<!-- source-sha256: ... -->` nicht mehr zur koreanischen Quelle passt |
| Berechtigungen | `contents: write` |

## Dokumentformat

Eine tägliche koreanische Ausgabe enthält in der Regel:

1. Bezugszeit und Untersuchungszeitraum (KST)
2. Überblick auf einen Blick (`한눈에 보는 핵심 요약`)
3. IT-Themen (`IT 이슈`)
4. Sicherheitsthemen (`보안 이슈`)
5. Kernpunkte, warum es wichtig ist, sowie Hinweise zu Reaktion oder Beobachtung für jedes Thema
6. Originalquellen (`출처`)

Von Unternehmen angekündigte Zahlen und Zeitpläne werden nach Möglichkeit von unabhängig bestätigten Fakten getrennt. Quellenlinks stehen in jeder Markdown-Datei.

## Repository-Struktur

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

Ein Datum finden Sie unter `news/YYYY-MM-DD.md` oder `news/en/YYYY-MM-DD.md`. Beispiel: `news/2026-12-27.md` und `news/en/2026-12-27.md`.
