<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# Daily IT News — Archive du digest quotidien d'actualités IT et sécurité

**Daily IT News** est une archive Markdown classée par date des **actualités IT quotidiennes, actualités IA et actualités de sécurité** en coréen (데일리 IT 뉴스 · IT·보안 뉴스 아카이브). Chaque numéro consigne les faits clés, pourquoi le sujet compte et ce qu'il faut surveiller, avec des liens vers les sources d'origine. Un workflow **GitHub Actions** publie ensuite une édition anglaise de chaque numéro coréen avec **Argos Translate** hors ligne.

Le workflow traduit des numéros déjà présents dans le dépôt. Il ne collecte, n'explore ni ne rédige les actualités.

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## Lire les actualités

- [Archive en coréen](news/) — un fichier par date KST, `news/YYYY-MM-DD.md`
- [Éditions anglaises](news/en/README.md) — mêmes dates, `news/en/YYYY-MM-DD.md`, listées de la plus récente à la plus ancienne
- [Exécutions du workflow de traduction](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

L'édition anglaise est une traduction de la sélection coréenne de ce jour-là, et non un panorama international distinct. De nombreux numéros anglais sont traduits automatiquement et n'ont pas tous fait l'objet d'une relecture professionnelle. Les noms, les termes techniques et les conseils de sécurité peuvent être inexacts ; vérifiez donc les sources primaires liées avant d'agir sur la base d'un compte rendu.

## Comment les éditions anglaises sont publiées

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml) s'exécute sur `ubuntu-latest` avec Python 3.11 lorsque `main` reçoit un push qui modifie `news/*.md`, `scripts/translate_news.py` ou le fichier de workflow. Il peut aussi être démarré avec **workflow_dispatch**. Il n'y a pas de déclencheur planifié.

1. Installer `argostranslate==1.11.0`, `stanza==1.10.1` et `torch==2.15.0`.
2. Exécuter `python scripts/translate_news.py`. Les éditions anglaises manquantes sont créées. Un fichier anglais existant n'est régénéré que s'il possède un marqueur `source-sha256` et que le hash de la source coréenne a changé. Les fichiers anglais sans ce marqueur sont traités comme édités à la main et laissés tels quels.
3. Vérifier avec `python -m unittest discover -s tests -v`, `python scripts/check_news.py` et `git diff --check`.
4. Si `news/` a changé, valider en tant que `github-actions[bot]` avec le message `Publish English translations of daily IT news` et pousser vers `main`.

La traduction conserve les liens Markdown, les URL, le code en ligne, les blocs de code, les identifiants CVE et GHSA, ainsi que les numéros de version. Un petit glossaire associe des titres récurrents tels que `한눈에 보는 핵심 요약` à `At a Glance`. Chaque fichier anglais généré commence par le hash de la source coréenne et une note indiquant qu'il a été traduit automatiquement. Lorsqu'une édition anglaise existe, le fichier coréen reçoit un lien vers celle-ci.

`scripts/check_news.py` échoue s'il manque une édition anglaise, si une URL source du fichier coréen est absente, si les liens de langue sont incorrects, ou si le nombre de titres `###` diffère.

## Démarrage rapide

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

Traduire une seule date :

```bash
python scripts/translate_news.py --date 2026-12-27
```

La première exécution de traduction télécharge le modèle Argos du coréen vers l'anglais s'il n'est pas déjà installé. Les tests unitaires utilisent un traducteur factice et n'ont pas besoin de ce modèle.

## Configuration

Il n'y a pas de fichier de configuration distinct. Le comportement est défini par le workflow et les scripts.

| Paramètre | Valeur |
| --- | --- |
| Déclencheurs | Push vers `main` pour `news/*.md`, `scripts/translate_news.py`, `.github/workflows/translate-news.yml` ; `workflow_dispatch` manuel |
| Runner | `ubuntu-latest`, Python 3.11, délai d'expiration de 50 minutes |
| Paquets | `argostranslate==1.11.0`, `stanza==1.10.1`, `torch==2.15.0` |
| Source de vérité | Fichiers coréens `news/YYYY-MM-DD.md` |
| Sortie | `news/en/YYYY-MM-DD.md` et l'index `news/en/README.md` |
| Régénération | Uniquement les fichiers anglais dont le marqueur `<!-- source-sha256: ... -->` ne correspond plus à la source coréenne |
| Permissions | `contents: write` |

## Format du document

Un numéro quotidien en coréen comprend généralement :

1. Heure de référence et fenêtre de recherche (KST)
2. Résumé en un coup d'œil (`한눈에 보는 핵심 요약`)
3. Sujets IT (`IT 이슈`)
4. Sujets de sécurité (`보안 이슈`)
5. Points clés, pourquoi cela compte, et notes de réponse ou de suivi pour chaque sujet
6. Sources d'origine (`출처`)

Les chiffres et calendriers annoncés par les entreprises sont séparés, dans la mesure du possible, des faits confirmés de manière indépendante. Les liens vers les sources figurent dans chaque fichier Markdown.

## Structure du dépôt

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

Trouvez une date avec `news/YYYY-MM-DD.md` ou `news/en/YYYY-MM-DD.md`. Exemple : `news/2026-12-27.md` et `news/en/2026-12-27.md`.
