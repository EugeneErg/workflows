# workflows

Shared GitHub Actions workflows of the ICU i18n translator packages. Each package calls them with a few lines,
so CI and releases are changed in one place.

## PHP CI — `php-ci.yml`

Pint, PHPStan and PHPUnit with coverage on PHP 8.3 and 8.4, and a syntax lint on the lowest supported PHP.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  ci:
    uses: EugeneErg/workflows/.github/workflows/php-ci.yml@main
```

| Input | Default | |
|---|---|---|
| `php-versions` | `["8.3", "8.4"]` | JSON list; PHPUnit 12 and Pint need PHP 8.3 |
| `extensions` | `intl, mbstring` | |
| `min-php` | `8.2` | lowest supported PHP, linted; `''` to skip |
| `lint-paths` | `src` | paths the lint checks, separated by spaces |

The package's `composer.json` has the scripts `lint` (`pint --test`) and `analyse` (`phpstan analyse`).

## Release on merge — `release.yml`

A pull request names the version it releases, on a line of its description:

```markdown
Release: **1.2.0**
```

Or it names the part of the version it raises — `major`, `minor` or `patch` — and the version is counted at the
merge from the latest release tag (`0.0.0` before the first), so pull requests open at the same time never claim
one number:

```markdown
Release: **minor**
```

When it is merged into `main`, the tag and the GitHub release are made at the merge commit, with the description
as notes (without that line and the generated footer); Packagist takes the tag from its webhook. A pull request
without the line (docs, chores) releases nothing. The job fails, creating nothing, when the version is neither
`X.Y.Z` nor `major`, `minor` or `patch`, is released already or is not greater than the latest release. To release another version, edit the
line before merging.

Pull requests may be merged one right after another: they are released one by one, in the order of the merges. Should
GitHub start a later one first, the earlier one is in its release already: its notes are added there and no version is
made for it.

```yaml
# .github/workflows/release.yml
name: Release

on:
  pull_request:
    types: [closed]
    branches: [main]

permissions:
  contents: write

jobs:
  release:
    if: github.event.pull_request.merged
    uses: EugeneErg/workflows/.github/workflows/release.yml@main
```

A package whose tags start with `v` (`v1.2.0`) passes the prefix; the line may name the version with it or without it:

```yaml
    uses: EugeneErg/workflows/.github/workflows/release.yml@main
    with:
      tag-prefix: v
```

## OpenAPI lint — `openapi-lint.yml`

The OpenAPI documents a package writes, checked by Redocly: `struct` (the schema of the version the document
declares) and `no-unresolved-refs` (every `$ref` leads somewhere, across files too). The style rules of Redocly's
recommended set are left out: they are a matter of taste, and a document written from code cannot follow them.

```yaml
# .github/workflows/openapi.yml
name: OpenAPI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  openapi:
    uses: EugeneErg/workflows/.github/workflows/openapi-lint.yml@main
    with:
      command: php tests/bin/write-openapi.php build/openapi
      documents: build/openapi/openapi.json
```

| Input | Default | |
|---|---|---|
| `command` | | writes the documents, after `composer install` |
| `documents` | | the documents to lint, separated by spaces; the files they refer to are checked through them |
| `php-version` | `8.4` | |
| `extensions` | `intl, mbstring` | |
| `redocly-version` | `2` | major version of `@redocly/cli` |
