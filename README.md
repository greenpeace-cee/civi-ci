# civi-ci

GitHub Actions CI for CiviCRM extensions, as two reusable workflows:

- [`tests.yml`](.github/workflows/tests.yml) builds a CiviCRM instance with
  [civibuild](https://github.com/civicrm/civicrm-buildkit) for every
  combination of a test matrix, installs the calling repository as an
  extension and runs its PHPUnit tests.
- [`civilint.yml`](.github/workflows/civilint.yml) runs CiviCRM's `civilint`
  and posts `phpcbf` fixes as suggested changes on pull requests.

## Tests

Add `.github/workflows/unit-tests.yml` to the extension repository:

```yaml
name: "Run unit tests"

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  tests:
    uses: greenpeace-cee/civi-ci/.github/workflows/tests.yml@main
```

That is all an extension without special needs has to do. The defaults
(CiviCRM 6.10 and master, PHP 8.1, MariaDB 11.4, `standalone-clean`,
`ubuntu-24.04`) are maintained here and apply to every extension that does
not override them. Commits whose message starts with `WIP` are skipped.

### Matrix

The matrix dimensions are JSON arrays. Each one is resolved in this order:

1. A repository or organization
   [variable](https://docs.github.com/en/actions/learn-github-actions/variables)
   named `CIVI_CI_<INPUT>`. Variables win over the workflow file so the matrix
   can be adjusted for one repository, or temporarily, without a commit.
2. The `with:` input of the calling workflow.
3. The default in `tests.yml`.

| Input        | Variable             | Default                      | Notes                                                   |
|--------------|----------------------|------------------------------|---------------------------------------------------------|
| `civicrm`    | `CIVI_CI_CIVICRM`    | `["6.10", "master"]`         | Passed to `civibuild create --civi-ver`                 |
| `php`        | `CIVI_CI_PHP`        | `["8.1"]`                    | Used for CLI (civibuild, cv, phpunit) and Apache        |
| `database`   | `CIVI_CI_DATABASE`   | `["mariadb:11.4"]`           | Docker image: `mariadb:<version>` or `mysql:<version>`  |
| `build-type` | `CIVI_CI_BUILD_TYPE` | `["standalone-clean"]`       | civibuild type, e.g. `drupal-clean`, `wp-demo`          |
| `os`         | `CIVI_CI_OS`         | `["ubuntu-24.04"]`           | Runner image                                            |
| `excludes`   | `CIVI_CI_EXCLUDES`   | `[]`                         | Combinations to skip, like `strategy.matrix.exclude`    |

```yaml
jobs:
  tests:
    uses: greenpeace-cee/civi-ci/.github/workflows/tests.yml@main
    with:
      civicrm: '["5.75", "6.10", "master"]'
      php: '["8.1", "8.3"]'
      build-type: '["drupal-clean"]'
      excludes: '[{"civicrm": "5.75", "php": "8.3"}]'
```

### Dependencies

Extensions that the tested extension depends on are cloned into the extension
directory before it is installed. One per line: a git URL, optionally followed
by a branch or tag. Dependencies that ship a `composer.json` get a
`composer install --no-dev`. Enabling them is left to `cv en`, which follows
the `<requires>` in `info.xml`.

```yaml
    with:
      dependencies: |
        https://github.com/Project60/org.project60.sepa.git
        https://github.com/Project60/org.project60.banking.git 1.0
        https://github.com/greenpeace-cee/mjwshared.git
```

### Install and test scripts

The remaining two steps are Bash scripts that can be replaced:

| Input            | Default                                         | Working directory                     |
|------------------|-------------------------------------------------|---------------------------------------|
| `install-script` | `cv en "$EXTENSION"`                            | The civibuild build (`$BUILD_DIR`)    |
| `test-script`    | `phpunit9 --log-junit "$JUNIT_DIR/phpunit.xml"` | The extension (`$EXT_DIR/$EXTENSION`) |

Both run with buildkit's `bin` on `$PATH` and these variables:

- `EXTENSION`: the extension key, from `info.xml` or the `extension` input.
- `EXT_DIR`: the CiviCRM extension directory. The repository was copied to
  `$EXT_DIR/$EXTENSION` before `install-script` runs.
- `BUILD_DIR`: the civibuild build directory (`cv` and `civibuild` work there).
- `JUNIT_DIR`: an empty directory for JUnit XML reports

```yaml
    with:
      install-script: |
        composer install --working-dir="$EXT_DIR/$EXTENSION" --no-dev
        cv en "$EXTENSION"
        cv api4 Setting.set '{"values": {"my_setting": "ci"}}'
      test-script: |
        phpunit9 --group headless --log-junit "$JUNIT_DIR/headless.xml"
        phpunit9 --group e2e --log-junit "$JUNIT_DIR/e2e.xml"
```

`phpunit9` picks `CIVICRM_UF=UnitTests` or the real CMS itself depending on
whether the suite contains headless or end-to-end tests. Set it explicitly in
`test-script` if a suite needs it before the first test boots.

### Redis

Extensions that talk to Redis can ask for a server with the `redis` input, a
Docker image. PHP's `redis` extension is installed too, and `$REDIS_SERVER`
(`host:port`) is set for `install-script` and `test-script`. Without the input,
there is no Redis. CiviCRM itself is not configured to use it for its caches.

```yaml
    with:
      redis: "redis:7"
      test-script: |
        MY_TEST_REDIS="$REDIS_SERVER" phpunit9 --log-junit "$JUNIT_DIR/phpunit.xml"
```

### Timeout

A test job is cancelled after 30 minutes. Extensions with slow suites or many
dependencies can raise the limit with `with: timeout-minutes: 60`.

## civilint

Add `.github/workflows/civilint.yml` to the extension repository:

```yaml
name: "civilint"

on:
  pull_request:

permissions:
  contents: read
  # Needed by reviewdog to post suggested changes as review comments.
  pull-requests: write

jobs:
  civilint:
    uses: greenpeace-cee/civi-ci/.github/workflows/civilint.yml@main
```

Like core's style check, it runs `civilint` (`php -l`, phpcs with the CiviCRM
coding standard, jshint) on pull requests only, over the files the pull request
touches; any finding in those files fails the job. Findings are reported as
inline annotations, and `phpcbf` fixes are posted as review suggestions via
reviewdog, which is why the caller has to grant `pull-requests: write`.

The workflow has two jobs. `civilint` lints with a read-only token and uploads
the `phpcbf` patch as an artifact; `Suggest phpcbf fixes` downloads the patch
and posts it. Only the second job gets `pull-requests: write`, and it runs
nothing from the pull request. Pull requests from forks get a read-only token
from GitHub, so their suggestions appear in the job log instead.

`php -l` checks against the first PHP version of the test matrix (the
`CIVI_CI_PHP` variable, or 8.1). Pass `with: php: "8.3"` to use another one.

## Security

Both workflows run code that this repository does not control: the calling
repository (on pull requests: the contributor's branch, including the workflow
file), civicrm-buildkit, CiviCRM, the dependencies and their Composer packages.
They are safe to run on anybody's pull request because the jobs that run this
code hold nothing worth stealing. Keep it that way:

- **Callers use `pull_request` and `push`, never `pull_request_target` or
  `workflow_run`.** Those run with the base repository's token and secrets;
  combined with a pull request's code they hand the repository to its author.
- **The token is read-only.** `tests.yml` sets `permissions: contents: read`
  itself, so it does not depend on the organization default or on the caller.
  The checkout does not keep the token in `.git/config`.
- **No secrets.** Neither workflow declares any, so callers cannot pass them.
  A secret given to the test job would be readable by all of the code above
  and by everyone who can push a branch to the calling repository.
- **Actions are pinned to commit SHAs**, with the version in a comment.
  Dependabot (`.github/dependabot.yml`) proposes updates; the reviewdog
  version in `civilint.yml` is updated by hand. Buildkit, CiviCRM and
  dependencies without a tag are not pinned.
- **GitHub-hosted runners only.** The test job uses `sudo`, makes the Apache
  configuration world-writable and runs the database without a root password,
  which is fine on a throw-away machine and nowhere else.
- **Callers reference `@main`.** Whoever can push to `main` here changes CI
  for every extension, including the private ones.

## Testing changes to civi-ci

Point the calling workflow at a branch of this repository:

```yaml
    uses: greenpeace-cee/civi-ci/.github/workflows/tests.yml@my-branch
```

Pushes to `main` and pull requests are checked with
[zizmor](https://docs.zizmor.sh) ([`zizmor.yml`](.github/workflows/zizmor.yml)),
which flags unpinned actions, token permissions that are wider than needed and
expressions expanded into shell scripts. It only reads the workflow files; it
does not run them.
