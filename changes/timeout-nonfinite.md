- Non-finite webhook and MCP server timeouts are now refused.
  A JSON number like `1e999` parses to infinity, which is `> 0`,
  so it passed the positive-number check as a timeout — an
  infinite (or NaN) timeout defeats the point of having one.
  Both `normalize_webhook_entry` and MCP server validation now
  require a finite value. 1 new selftest.
