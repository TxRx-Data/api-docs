# TxRx Data API Reference

The published REST API references for Rumo and Vista, served by GitHub Pages at https://txrx-data.github.io/api-docs/.

Don't edit the files under `rumo/` and `vista/` by hand. They are built from the API docs sources in
TxRx-Data/srt-proxy (`docs/api/src`) and pushed here by its `api-docs` workflow when a release build succeeds
(`rumo-v*` and `vista-v*` tags). Each folder holds `index.html` and `version.txt`, the release it was built from.

To republish a release by hand, run the `api-docs` workflow in TxRx-Data/srt-proxy with the tag, e.g. `rumo-v2.17`.
