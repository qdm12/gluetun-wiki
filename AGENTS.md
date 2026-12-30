# AGENTS

Guidance for AI agents working on this repository.

## What this repository is

The Markdown source of the [Gluetun wiki](https://github.com/qdm12/gluetun-wiki).

The `latest` branch documents the `:latest` image, which Gluetun builds from its `master` branch.
The release branches `v3.41`, `v3.40`, and so on document the matching Gluetun releases, and they are the backport targets.
The `v3` branch always points to the last stable release branch, and `latest` is the default branch.

## Check a fact in the Gluetun source

Never document an option from memory, and never assume a wiki page is right because it exists: some pages run ahead of the released version.
Environment variables are read and validated in `internal/configuration/settings` of Gluetun, and retro (renamed) keys are declared there with `reader.RetroKeys(...)` or `reader.IsRetro(...)`.

```sh
git clone https://github.com/qdm12/gluetun.git /tmp/gluetun
cd /tmp/gluetun
git grep -n "OPTION_NAME" v3.41.4 -- internal # released version
git grep -n "OPTION_NAME" master  -- internal # :latest image
```

## Commit message conventions

Titles are `type(scope): summary`, in the imperative mood, in lower case, and without a trailing period.

- `feat`:
  - something Gluetun gained after the last stable release of Gluetun (i.e. `v3.41.0`), that is only in `master` and therefore only in the `:latest` image.
  - some new documentation that applies to both the last release of Gluetun and the `master` branch.
  - as the last commit description bullet point, it should be mentioned to which wiki branches this commit applies (i.e. `latest`, `v3.41`, etc. - max up to two release branches)
- `fix`: wiki content which is wrong, missing, or outdated with respect to Gluetun. Removing a provider or an option which no longer exists is a `fix` as well.
  - as the last commit description bullet point, it should be mentioned to which wiki branches this commit applies (i.e. `latest`, `v3.41`, etc. - max up to two release branches)
- `chore`: maintenance, such as tooling, lint, or this file.
- No `docs` type: the whole repository is documentation, so a documentation change is either a `fix` or a `feat`.

The scope is the file or directory the commit addresses, as a path with no `.md` extension, for instance `fix(setup/options/dns): document the built-in DNS server option` or `fix(setup/providers): remove the server regions filter of Privado and VPN Unlimited`.
When a topic spans several directories, drop the scope, for instance `fix: remove the perfect privacy provider`.

Description bullet points are short, one line each, and explain why the change is needed rather than how it was made.

Commits are atomic per **topic**, not per file.

## Content conventions

- For table of options (i.e. `setup/options/*.md`):
  - set the option next to the closest related row
  - set the option lower in the table if more niche, or higher if more useful/popular to use.
- Specify provider specific detail in `setup/providers/<provider>.md`
- Do not quote a number of servers or any other data which changes with the [gluetun-servers](https://github.com/qdm12/gluetun-servers) updates.
- Use the American spelling, CI runs `misspell` with the `US` locale.

## Checks to run before committing

```sh
rumdl check .         # Markdown lint
misspell -locale US . # spelling
```

CI runs both, with `yamllint` and `linkspector` (configured by `.linkspector.yml`), in `.github/workflows/ci.yml`.
