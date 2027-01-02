- Automation intervals are capped at 366 days: an absurd interval
  like `999999999d` used to be stored, then next-due arithmetic
  overflowed the datetime range with a raw `OverflowError` once the
  job had run once. Oversized intervals (including thousands of
  digits) are now refused cleanly at creation. Adds 1 selftest.
