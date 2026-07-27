# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **GitHub profile README** repo (`ankit-thesys/ankit-thesys`). Its only tracked file is `README.md`, which GitHub renders on the owner's profile page. There is intentionally:

- No application source code, package manager, or dependency manifest.
- No build, lint, or test tooling (nothing to install, build, or test).
- No services to run.

The update script is therefore a no-op — do not add dependency-install steps.

### Previewing the README ("running" the product)

The product's core behavior is that `README.md` renders as a profile page. To preview it locally with GitHub-accurate rendering (the authenticated `gh` CLI is available):

```bash
gh api --method POST /markdown -f mode=gfm -f context=ankit-thesys/ankit-thesys -f text="$(cat README.md)" > /tmp/body.html
# wrap /tmp/body.html in an HTML page (github-markdown-css works well) and serve, e.g.:
python3 -m http.server 8099   # then open http://localhost:8099/
```

Notes:
- The README embeds external images: shields.io badges, `readme-typing-svg.demolab.com`, and `github-readme-stats.vercel.app`. These require network access. The `github-readme-stats` images are third-party and occasionally rate-limit / fail to load in sandboxed environments — this is not a repo defect.
