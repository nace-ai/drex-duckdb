# Changelog

The extension's version comes from its git tag (`git describe`), which DuckDB's build passes in as `EXT_VERSION_DREX`.
It is reported by `duckdb_extensions()` and sent as `drex-duckdb/<version>` in `User-Agent` and `X-Nace-Client`.

## v0.1.1

- Images work again on Drex's current models. The extension decides whether a model reads images from
  `GET /v1/models`, and recognised only `drex-max` and `drex-max-v1.1`. Drex now serves `drex-max-v1.2` and
  `drex-max-v2`, with `drex-latest` pointing to `drex-max-v2` and every earlier id (including the default
  `drex-v2.0`, `drex-max` and `drex-max-v1.1`) served by `drex-max-v1.2`, so every image call was refused at bind time.
  `drex-max-v1.2` and `drex-max-v2` now read images, and so does every id `GET /v1/models` lists with `alias_for`
  set to one of them.
- The error for images on a model that reads none suggests `drex-max-v2` instead of the retired `drex-max`.
- Docs recommend `drex-latest` and `drex-max-v2` for images.
- OpenRouter app attribution and key isolation, and docs that recommend `drex-latest` instead of retired ids.

## v0.1.0

- First public release: `prompt_drex` and `drex_decide`, the `nace` secret type, and OpenRouter support.
