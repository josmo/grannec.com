# grannec.com

Personal site for Joachim Hill-Grannec. Static HTML/CSS/JS, no build step.

## Deploy

Pushing to `main` runs `.github/workflows/main.yml`, which syncs the pages (`*.html`) and `assets/` to the `grannec.com` S3 bucket and invalidates CloudFront. Nothing else in the repo is published.

## Local setup

```sh
direnv allow                 # nix dev shell: prek, actionlint, zizmor, yamllint, awscli2, aws-sso-cli
prek install --install-hooks # pre-commit + commit-msg (Conventional Commits) hooks
apm install                  # agent packs from apm.yml (not in nixpkgs; install apm separately)
```

CI runs the same hooks with `prek run --all-files`.
