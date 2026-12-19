# CLAUDE.md: rules for AI assistants in this repo

- Read `DESIGN.md` before changing any page. **Never change page wording**: Google's OAuth
  review checks it, and `tests/site_check.py` fails if required phrases go missing.
- Plain HTML on Basecoat. No second CSS framework, no JavaScript, no build step.
- A new page goes in `sitemap.xml` and in `PAGES` in `tests/site_check.py`.
- Credit outside code in `README.md` with its licence and author.
- Commit as `171078628+zezoworkplace@users.noreply.github.com`.

## Second brain and playbooks

Cross-project decisions, lessons and playbooks live in the private repo `zezoworkplace/azad-brain`.
At the start of every session, read its `brain/index.md`, `docs/playbooks/MASTER.md` and
`docs/playbooks/website.md`. Search it (`python3 tools/brain_search.py TERM --all`) before any
design or tool recommendation. If a playbook and this file differ, this file wins.
