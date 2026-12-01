<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Parse Open Graph, Twitter Card & Link-Preview Metadata in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-opengraph/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-opengraph/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-opengraph/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-opengraph?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/opengraph/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSD Zero Clause License-blue" alt="License: BSD Zero Clause License"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-opengraph</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Every link preview in a chat app comes from a handful of `<meta>` tags: the
[Open Graph protocol](https://ogp.me) (`og:title`, `og:image`, …), Twitter Cards, and
plain HTML (`<title>`, `<meta name="description">`, `<link rel="canonical">`). This worker
reads them in SQL, either from **HTML text you already have** or **straight from URLs**.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/opengraph/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'opengraph' AS opengraph (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-opengraph'
);

-- Pull the title and preview image out of an HTML document
SELECT og.title, og.image FROM (SELECT opengraph.main.parse_opengraph('<html lang="en"><head><title>Fallback</title><meta property="og:title" content="Rock &amp; Roll"><meta property="og:image" content="/cover.png"></head></html>') AS og);

-- Resolve a relative og:image against the page URL
SELECT opengraph.main.parse_opengraph('<html lang="en"><head><title>Fallback</title><meta property="og:title" content="Rock &amp; Roll"><meta property="og:image" content="/cover.png"></head></html>', 'https://example.com/music/').image AS image;

-- Build article preview cards from crawled HTML: title and absolute image from parse_opengraph(html, base_url), plus the article:tag keywords (not in the summary) collected from opengraph_tags
WITH pages(page_url, html) AS (VALUES ('https://blog.example.com/posts/duckdb', '<title>Blog</title><meta property="og:title" content="Why DuckDB"><meta property="og:image" content="/img/duck.png"><meta property="article:tag" content="duckdb"><meta property="article:tag" content="sql">'), ('https://blog.example.com/posts/hello', '<title>Hello, world</title><meta property="article:tag" content="intro">')) SELECT page_url, og.title, og.image, article_tags FROM (SELECT page_url, opengraph.main.parse_opengraph(html, page_url) AS og, [t.content FOR t IN opengraph.main.opengraph_tags(html) IF t.property = 'article:tag'] AS article_tags FROM pages) ORDER BY page_url;
```

## Documentation

- **[Orchard: Parse Open Graph, Twitter Card & Link-Preview Metadata](https://query.farm/products/orchard/connectors/opengraph/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/opengraph/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (parser, charsets, fetch against a fixture site)
make test-sql                  # test/sql/*.test through DuckDB (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs, including vgi-lint (100/100)
```

## License

BSD Zero Clause License, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
