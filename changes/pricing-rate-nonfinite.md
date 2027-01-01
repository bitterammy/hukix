- Config validation: non-finite `pricing` rates are now refused.
  A JSON number like `1e999` parses to infinity even though the
  literal `Infinity`/`NaN` spellings are rejected, and infinity
  is not `< 0`, so it passed as a per-1M-token rate and poisoned
  every cost estimate; rates must now be finite. 1 new selftest.
