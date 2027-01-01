<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Daily IT News — 일일 IT·보안 뉴스 다이제스트 아카이브

**Daily IT News**는 한국어 **일일 IT 뉴스, AI 뉴스, 보안 뉴스**를 날짜별로 정리한 Markdown 아카이브입니다 (데일리 IT 뉴스 · IT·보안 뉴스 아카이브). 각 호는 핵심 사실, 해당 소식이 중요한 이유, 지켜볼 점을 원문 출처 링크와 함께 기록합니다. 이후 **GitHub Actions** 워크플로가 오프라인 **Argos Translate**로 각 한국어 호의 영어판을 게시합니다.

이 워크플로는 이미 저장소에 있는 호를 번역합니다. 뉴스를 수집하거나 크롤링하거나 작성하지는 않습니다.

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## 뉴스 읽기

- [한국어 아카이브](news/) — KST 날짜마다 파일 하나, `news/YYYY-MM-DD.md`
- [영어판](news/en/README.md) — 같은 날짜, `news/en/YYYY-MM-DD.md`, 최신순으로 나열
- [번역 워크플로 실행 기록](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

영어판은 그날의 한국어 선별 기사를 번역한 것이며, 별도의 해외 뉴스 모음이 아닙니다. 많은 영어 호는 기계 번역이며 전문 교정이 모두 끝난 문서는 아닙니다. 고유명사, 기술 용어, 보안 권고는 틀릴 수 있으므로, 보도를 바탕으로 행동하기 전에 연결된 1차 출처를 확인하세요.

## 영어판이 게시되는 방식

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml)은 `main`에 `news/*.md`, `scripts/translate_news.py`, 또는 워크플로 파일을 변경하는 푸시가 들어오면 Python 3.11과 함께 `ubuntu-latest`에서 실행됩니다. **workflow_dispatch**로도 시작할 수 있습니다. 예약 트리거는 없습니다.

1. `argostranslate==1.11.0`, `stanza==1.10.1`, `torch==2.15.0`을 설치합니다.
2. `python scripts/translate_news.py`를 실행합니다. 없는 영어판은 새로 만듭니다. 기존 영어 파일은 `source-sha256` 표시가 있고 한국어 원문 해시가 바뀐 경우에만 다시 생성합니다. 그 표시가 없는 영어 파일은 손으로 편집된 것으로 보고 그대로 둡니다.
3. `python -m unittest discover -s tests -v`, `python scripts/check_news.py`, `git diff --check`로 검증합니다.
4. `news/`가 바뀌었으면 `github-actions[bot]`이 `Publish English translations of daily IT news` 메시지로 커밋하고 `main`에 푸시합니다.

번역은 Markdown 링크, URL, 인라인 코드, 코드 펜스, CVE 및 GHSA ID, 버전 번호를 유지합니다. 작은 용어집이 `한눈에 보는 핵심 요약` 같은 반복 제목을 `At a Glance`로 대응합니다. 생성된 각 영어 파일은 한국어 원문 해시와 자동 번역되었다는 안내로 시작합니다. 영어판이 있으면 한국어 파일에 그 영어판으로 가는 링크가 붙습니다.

`scripts/check_news.py`는 영어판이 없거나, 한국어 파일의 출처 URL이 빠져 있거나, 언어 링크가 잘못되었거나, `###` 제목 개수가 다르면 실패합니다.

## 빠른 시작

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

특정 날짜만 번역:

```bash
python scripts/translate_news.py --date 2026-12-27
```

첫 번역 실행은 한국어-영어 Argos 모델이 아직 설치되어 있지 않으면 해당 모델을 내려받습니다. 단위 테스트는 가짜 번역기를 사용하므로 그 모델이 필요하지 않습니다.

## 구성

별도의 설정 파일은 없습니다. 동작은 워크플로와 스크립트가 정의합니다.

| 설정 | 값 |
| --- | --- |
| 트리거 | `news/*.md`, `scripts/translate_news.py`, `.github/workflows/translate-news.yml`에 대한 `main` 푸시; 수동 `workflow_dispatch` |
| 러너 | `ubuntu-latest`, Python 3.11, 제한 시간 50분 |
| 패키지 | `argostranslate==1.11.0`, `stanza==1.10.1`, `torch==2.15.0` |
| 기준 원문 | 한국어 파일 `news/YYYY-MM-DD.md` |
| 출력 | `news/en/YYYY-MM-DD.md` 및 목록 `news/en/README.md` |
| 재생성 | `<!-- source-sha256: ... -->` 표시가 한국어 원문과 더 이상 일치하지 않는 영어 파일만 |
| 권한 | `contents: write` |

## 문서 형식

하루치 한국어 호는 대체로 다음을 포함합니다.

1. 기준 시각과 조사 범위(KST)
2. 한눈에 보는 요약(`한눈에 보는 핵심 요약`)
3. IT 이슈(`IT 이슈`)
4. 보안 이슈(`보안 이슈`)
5. 각 이슈의 핵심 내용, 중요한 이유, 대응 또는 관찰 메모
6. 원문 출처(`출처`)

기업이 발표한 수치와 일정은 가능한 한 독립적으로 확인된 사실과 구분합니다. 출처 링크는 각 Markdown 파일 안에 있습니다.

## 저장소 구조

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

날짜는 `news/YYYY-MM-DD.md` 또는 `news/en/YYYY-MM-DD.md`로 찾습니다. 예: `news/2026-12-27.md` 및 `news/en/2026-12-27.md`.
