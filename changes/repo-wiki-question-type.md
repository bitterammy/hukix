- `repo_wiki` ask now refuses a non-string question with a clean
  error instead of leaking a raw `AttributeError` from
  `question.lower()`. Adds 1 selftest.
