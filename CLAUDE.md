# PMW QA plan (redirect page)

This repo is now only a GitHub Pages stub. `index.html` tells visitors the PMW QA Automation Plan moved to the interactive version in Claude (https://claude.ai/artifact/AeeFGHUYWw327UPvThMqE2), and `README.md` says the same.

- **Edit the plan in the Claude artifact**, not here. Change this repo only if the plan's link moves or the page should be retired.
- The QA tooling itself lives in `D:\Projects\pmw-site-qa`.
- No build, no package.json and no tests: check a change by opening `index.html` in the browser and confirming the link works.

## Gotchas

- The repo is **public** and published to GitHub Pages: no client names, build addresses, passwords or links that need a login beyond the artifact link.
- Owned by **CeeZ-12**: push with that account's token for the one command (`GH_TOKEN=$(gh auth token --user CeeZ-12) git push ...`) and commit with `339784612+CeeZ-12@users.noreply.github.com`.
- Pushing to `main` publishes; open a PR for anything beyond a link change.
- `.gitattributes` keeps LF line endings so Windows and Mac checkouts match.
