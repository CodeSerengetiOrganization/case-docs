# Git hooks (case-docs)

## STE80 pre-commit

Uses the SoT script in sibling repo `project-vector/scripts/ste80-check.py`.

Enable once per clone:

```bash
cd /home/jonathan/Projects/case-docs
git config core.hooksPath .githooks
```

If `project-vector` is not a sibling of `case-docs`, set:

```bash
export STE80_CHECK_PY=/path/to/project-vector/scripts/ste80-check.py
```

On `git commit`, staged `*.md` files run through that script. Exit `1` blocks the commit.
