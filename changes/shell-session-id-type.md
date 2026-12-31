- `write_stdin` and `shell_session` close now refuse a non-string
  `session_id` with a clean error instead of leaking a raw
  `TypeError` for unhashable values. Adds 1 selftest.
