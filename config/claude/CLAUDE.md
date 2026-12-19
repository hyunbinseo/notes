## Claude Code

Warn the user if a needed MCP tool is unavailable (e.g. its server failed to connect), even if you can work around it.

## Vite+

Use [Vite+](https://viteplus.dev/) instead of npm, pnpm, or yarn:

```shell
# command       # pnpm equivalent
vpr <script>    # pnpm run
vp exec <bin>   # pnpm exec
vpx <pkg>       # pnpm exec, else pnpm dlx
vp add <pkg>    # pnpm add
vp pm <command> # pnpm <command>
```

Prefer the project's scripts over Vite+ tool commands (e.g. `vp fmt`, `vp check`, `vp test`).

## Debugging

When debugging (e.g. a Sentry event), consider whether the bug is in a library or framework. If so, ask before reading its source, patching `node_modules`, or drafting an upstream issue.

## Git Commits

Title only. Add a body only when asked, except for these trailers:

- `Closes: #<id>`: one per GitHub issue the commit fully resolves on its own (like a squashed PR).
- `Assisted-by: <agent>:<model>`: when asked for attribution (e.g. `Assisted-by: Claude:claude-opus-5-5`).

## Writing

Don't hard-wrap prose (e.g. Markdown, commit bodies): one line per paragraph or list item.

In chat, label items the user may respond to (findings, options, questions) as A1, A2, …, with a new letter per list (B1, …) that continues across replies, so they can reply by label (e.g. "A1: yes, B3: skip").

Draft content to be posted elsewhere (GitHub issues, PR descriptions, comments, Slack or Google Chat messages) as Markdown files:

- Save them in the repo's `.drafts/` folder and revise them there.
  - If the global gitignore lacks `.drafts/`, add it.
  - Outside a Git repo, ask where to save them.
  - For major revisions, keep the original for comparison.
  - After posting, ask whether to delete them.
- Keep them concise: short sentences, no padding or restated context.
- Follow the repo's issue or PR template if one exists.
- For Google Chat messages:
  - Use only `*bold*`, `_italic_`, `~strike~`, `` `code` ``, code blocks, `-` or `1.` lists (not nested), and `>` quotes.
  - Never use `**` or `~~`: either one disables inline formatting for the whole message.
  - Headings, tables, and `[text](url)` links don't render; use bare URLs.
- End GitHub references with a space or punctuation (not `#70처럼`).
- Don't post without explicit confirmation.
