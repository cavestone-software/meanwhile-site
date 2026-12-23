# meanwhile-site

The public pages for Meanwhile, the iPhone planner: privacy policy, terms and support. Served from our own web server at <https://usemeanwhile.co.uk/>, behind Cloudflare (infra repo, `tofu/static.tf`). Every push to `main` publishes it, through `.github/workflows/deploy.yml`.

- Plain HTML only: there's nothing to build. The workflow uploads the files (not `README.md` or `.github`) with this site's own deploy key, which can only publish this site.
- The privacy policy goes at `privacy/index.html`, so it's served at `/privacy/`. Its text comes from agent-studio-trial (#239) once approved.
