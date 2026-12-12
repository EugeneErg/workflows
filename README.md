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

When it is merged into `main`, the tag and the GitHub release are made at the merge commit, with the description
as notes (without that line and the generated footer); Packagist takes the tag from its webhook. A pull request
without the line (docs, chores) releases nothing. The job fails, creating nothing, when the version is not
`X.Y.Z`, is released already or is not greater than the latest release. To release another version, edit the
line before merging.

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
