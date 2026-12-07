<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Bureau of Labor Statistics Data in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-bls/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-bls/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-bls/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-bls?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/bls/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-bls</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Query Bureau of Labor Statistics employment, inflation, wage and productivity
series from DuckDB through a Python VGI worker.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/bls/">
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

ATTACH 'bls' AS bls (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-bls@v0.2.0 vgi-bls-worker'
);

-- Show the columns surveys() returns without an API key: binding the
-- function with LIMIT 0 resolves its schema and makes no BLS API request
SELECT * FROM bls.main.surveys() LIMIT 0;

-- Discover BLS surveys
SELECT survey_abbreviation, survey_name
FROM bls.main.surveys()
ORDER BY survey_abbreviation;

-- Discover popular series
SELECT series_id
FROM bls.main.popular_series(survey := 'CU')
ORDER BY series_id;
```

## Documentation

- **[Orchard: Bureau of Labor Statistics Data](https://query.farm/products/orchard/connectors/bls/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/bls/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

### Discover survey and series identifiers

```sql
SELECT survey_abbreviation, survey_name FROM bls.main.surveys() ORDER BY survey_abbreviation;
SELECT series_id FROM bls.main.popular_series(survey := 'CU') ORDER BY series_id;
SELECT year, period, value FROM bls.main.observations(['LNS14000000'], 2024, 2024) ORDER BY year, period;
```

`popular_series()` is a subset, not an exhaustive catalog. Use the
[BLS data tools](https://www.bls.gov/data/) to find other series and the
[series id formats](https://www.bls.gov/help/hlpforma.htm) to understand their
components. `series()` requires identifiers you already know and registration;
it retrieves descriptions rather than searching the entire catalog.
