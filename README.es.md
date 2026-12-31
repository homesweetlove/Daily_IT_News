<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Daily IT News — Archivo del resumen diario de noticias de TI y seguridad

**Daily IT News** es un archivo Markdown organizado por fechas de **noticias diarias de TI, noticias de IA y noticias de seguridad** en coreano (데일리 IT 뉴스 · IT·보안 뉴스 아카이브). Cada número registra los hechos clave, por qué importa la noticia y qué conviene vigilar, con enlaces a las fuentes originales. Después, un flujo de trabajo de **GitHub Actions** publica una edición en inglés de cada número en coreano con **Argos Translate** sin conexión.

El flujo de trabajo traduce números que ya están en el repositorio. No recopila, rastrea ni redacta las noticias.

[![Publish English news editions](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml/badge.svg)](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](.github/workflows/translate-news.yml)
[![Argos Translate 1.11.0](https://img.shields.io/badge/Argos%20Translate-1.11.0-4B8BBE)](scripts/translate_news.py)
[![Markdown archive](https://img.shields.io/badge/Archive-Markdown-000000?logo=markdown&logoColor=white)](news/)
[![Korean and English](https://img.shields.io/badge/Languages-Korean%20%7C%20English-24292f)](news/en/README.md)

## Leer las noticias

- [Archivo en coreano](news/) — un archivo por fecha KST, `news/YYYY-MM-DD.md`
- [Ediciones en inglés](news/en/README.md) — las mismas fechas, `news/en/YYYY-MM-DD.md`, listadas de la más reciente a la más antigua
- [Ejecuciones del flujo de traducción](https://github.com/homesweetlove/Daily_IT_News/actions/workflows/translate-news.yml)
- [한국어 README](./README.ko.md)

La edición en inglés es una traducción de la selección en coreano de ese día, no un resumen internacional aparte. Muchos números en inglés están traducidos automáticamente y no todos han pasado por una edición profesional. Los nombres, los términos técnicos y los consejos de seguridad pueden ser incorrectos, así que consulte las fuentes primarias enlazadas antes de actuar a partir de un informe.

## Cómo se publican las ediciones en inglés

```mermaid
flowchart LR
  A["Korean issue<br/>news/YYYY-MM-DD.md"] -->|"push to main<br/>or workflow_dispatch"| B["GitHub Actions<br/>translate-news.yml"]
  B --> C["Argos Translate<br/>Korean to English"]
  C --> D["English edition<br/>news/en/YYYY-MM-DD.md"]
  D --> E["Checks<br/>unittest and check_news.py"]
  E --> F["Commit English editions<br/>and news/en/README.md"]
```

[`.github/workflows/translate-news.yml`](.github/workflows/translate-news.yml) se ejecuta en `ubuntu-latest` con Python 3.11 cuando `main` recibe un push que cambia `news/*.md`, `scripts/translate_news.py` o el archivo del flujo de trabajo. También se puede iniciar con **workflow_dispatch**. No hay un disparador programado.

1. Instalar `argostranslate==1.11.0`, `stanza==1.10.1` y `torch==2.15.0`.
2. Ejecutar `python scripts/translate_news.py`. Se crean las ediciones en inglés que falten. Un archivo en inglés existente solo se regenera cuando tiene un marcador `source-sha256` y el hash de la fuente en coreano cambió. Los archivos en inglés sin ese marcador se tratan como editados a mano y se dejan intactos.
3. Verificar con `python -m unittest discover -s tests -v`, `python scripts/check_news.py` y `git diff --check`.
4. Si `news/` cambió, confirmar como `github-actions[bot]` con el mensaje `Publish English translations of daily IT news` y hacer push a `main`.

La traducción conserva los enlaces Markdown, las URL, el código en línea, los bloques de código, los identificadores CVE y GHSA, y los números de versión. Un glosario breve asigna encabezados recurrentes como `한눈에 보는 핵심 요약` a `At a Glance`. Cada archivo en inglés generado empieza con el hash de la fuente en coreano y una nota de que se tradujo automáticamente. Cuando existe una edición en inglés, el archivo en coreano recibe un enlace a ella.

`scripts/check_news.py` falla si falta una edición en inglés, si falta una URL de fuente del archivo en coreano, si los enlaces de idioma son incorrectos o si el recuento de encabezados `###` no coincide.

## Inicio rápido

```bash
git clone https://github.com/homesweetlove/Daily_IT_News.git
cd Daily_IT_News
python -m pip install 'argostranslate==1.11.0' 'stanza==1.10.1' 'torch==2.15.0'
python scripts/translate_news.py
python -m unittest discover -s tests -v
python scripts/check_news.py
```

Traducir una sola fecha:

```bash
python scripts/translate_news.py --date 2026-12-27
```

La primera ejecución de traducción descarga el modelo Argos de coreano a inglés si aún no está instalado. Las pruebas unitarias usan un traductor simulado y no necesitan ese modelo.

## Configuración

No hay un archivo de configuración aparte. El comportamiento lo definen el flujo de trabajo y los scripts.

| Ajuste | Valor |
| --- | --- |
| Disparadores | Push a `main` para `news/*.md`, `scripts/translate_news.py`, `.github/workflows/translate-news.yml`; `workflow_dispatch` manual |
| Ejecutor | `ubuntu-latest`, Python 3.11, tiempo límite de 50 minutos |
| Paquetes | `argostranslate==1.11.0`, `stanza==1.10.1`, `torch==2.15.0` |
| Fuente de verdad | Archivos en coreano `news/YYYY-MM-DD.md` |
| Salida | `news/en/YYYY-MM-DD.md` y el índice `news/en/README.md` |
| Regeneración | Solo los archivos en inglés cuyo marcador `<!-- source-sha256: ... -->` ya no coincide con la fuente en coreano |
| Permisos | `contents: write` |

## Formato del documento

Un número diario en coreano suele incluir:

1. Hora de referencia y ventana de investigación (KST)
2. Resumen de un vistazo (`한눈에 보는 핵심 요약`)
3. Asuntos de TI (`IT 이슈`)
4. Asuntos de seguridad (`보안 이슈`)
5. Puntos clave, por qué importa, y notas de respuesta o seguimiento para cada asunto
6. Fuentes originales (`출처`)

Las cifras y los calendarios anunciados por empresas se separan, cuando es posible, de los hechos confirmados de forma independiente. Los enlaces a las fuentes están dentro de cada archivo Markdown.

## Estructura del repositorio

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

Busque una fecha con `news/YYYY-MM-DD.md` o `news/en/YYYY-MM-DD.md`. Ejemplo: `news/2026-12-27.md` y `news/en/2026-12-27.md`.
