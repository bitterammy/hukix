- `serve_site` refuses a non-string `script` (a list/dict used to
  crash the package-scripts lookup with a raw `TypeError:
  unhashable type`) and a boolean or fractional `port` (`port=1.5`
  and `port=True` silently bound port 1). Adds 1 selftest.
