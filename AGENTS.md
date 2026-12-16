Before finalizing changes, lint and format edited files (skip files outside this project).

```shell
vp check --fix --no-error-on-unmatched-pattern <files>
```

When editing `config/`, diff reference files against the versions on this computer, ignoring formatting and settings missing from the repo. Ask which side to keep. The full list is in `config/README.md`.
