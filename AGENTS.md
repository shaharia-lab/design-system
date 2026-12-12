# AGENTS.md

Open-source design systems published by Shaharia Lab. The repository root is an
npm workspaces monorepo where each top-level design system directory is an
independently published `@shaharia-lab/<system>` package.

## Repository layout

- `package.json` / `package-lock.json` — npm workspace root (`pack:dry` script).
- `agento-code/` — `@shaharia-lab/agento-code` design system:
  - `readme.md` — source of truth for brand voice, foundations, and rules.
  - `SKILL.md` / `INSTALL.md` — agent skill entry point and project install guide.
  - `tokens/`, `base.css`, `styles.css` — CSS custom properties and stylesheets.
  - `components/` — React primitives (`.jsx`, `.d.ts`, `.prompt.md`).
  - `guidelines/`, `ui_kits/`, `templates/`, `explorations/`, `assets/` — rendered references and brand assets.
- `.github/workflows/publish.yml` — tag-driven npm trusted publishing (`<system>@<version>`) with provenance.

## Commands

```bash
# Link workspaces from lockfile
npm ci

# Inspect exact tarball contents for every workspace package (mirrors publish.yml)
npm run pack:dry
```

### Releasing a design system

Releases are triggered only by explicit tags in the format `<directory>@<version>`:

```bash
npm version <version> --workspace @shaharia-lab/<system> --no-git-tag-version
git commit -am "<system> <version>"
git tag <system>@<version>
git push origin main --tags
```

`publish.yml` verifies that the tag version matches `<system>/package.json`, runs
`npm pack --dry-run`, and publishes to npm via OIDC trusted publishing. Nothing
publishes on a plain push to `main`.

## Git hooks

Install the local Git hooks once per clone:

```bash
pre-commit install --install-hooks
```

- **Commit stage (`pre-commit`)**: merge/case conflict checks, large file and private key guards, YAML/JSON validation, `.env` file guard, `no-commit-to-branch` on `main`, and `actionlint` on workflows.
- **Push stage (`pre-push`)**: `npm run pack:dry` (`npm pack --workspaces --dry-run`), mirroring the tarball inspection step in `.github/workflows/publish.yml`.

Keep `.pre-commit-config.yaml` in sync with `.github/workflows/publish.yml` when workflow checks change.

## Conventions

- Keep `<system>/readme.md` as the single source of truth; tokens, components, and guideline pages must stay consistent with it.
- When adding a new design system directory, give it its own `package.json` (`@shaharia-lab/<system>`, `repository.directory`, `publishConfig.access: "public"`), add it to root `workspaces`, and list it in `README.md`.
- Pin all GitHub Actions in `.github/workflows/` to full 40-character commit SHAs with a trailing `# vX.Y.Z` comment.
