- `repo_diagram` now scans JS/TS imports with a comment before the
  specifier (webpack magic comments in dynamic `import()`, plus
  `from /* c */ "..."` and `require(/* c */ "...")`), which used to
  drop those import edges. Adds one selftest.
