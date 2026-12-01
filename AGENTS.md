# Maintaining this collection

The [README](README.md) is for browsing, installing, and using skills. Keep
installation instructions there.

- **Add:** Put each skill and its supporting files in `skills/<name>/`. The
  `SKILL.md` front matter must have a unique `name` matching the directory and a
  `description` that says when to use it. Add it to the README catalogue.
- **Import or update:** Copy the complete skill directory from a specific upstream
  commit. Check that the licence permits redistribution and keep the licence and
  notices with the skill. Use flat front matter: `author`, `upstream` (a link to
  the exact upstream `SKILL.md` at its full commit SHA), `license` (an SPDX
  identifier), and `license-url` (the upstream licence at the same commit).
  Review dependencies and preserve intentional local edits.
- **Original skills:** Set `author: Jacob Tomlinson` and `license: MIT`. The
  root [LICENSE](LICENSE) applies; omit the upstream fields.
- **Remove or rename:** Update the README and any skills that reference the old
  name. Flag the change so consumers can remove stale installations.
- **Reference:** Use the stable front-matter name when invoking another skill and
  a relative link such as `skills/grilling/` in repository docs. Keep
  external recommendations separate from installable entries.
- **Check:** Run `npx skills add . --list` from the repository root. Confirm new
  skills are listed and removed skills are absent.

## Commit and push

Check whether the authenticated GitHub account has write access to the upstream
repository:

```sh
gh api repos/jacobtomlinson/skills --jq '.permissions.push // false'
```

If this prints `true`, start from the latest upstream `main`, commit the
validated changes, and push them straight to upstream `main` without opening a
PR. Respect branch protection and use a normal push, never a force push. If the
account lacks write access or GitHub requires a PR, use a PR instead.
