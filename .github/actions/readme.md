# Composite Actions

These are shared actions, meant to be used in projects' github workflows. Read more about [composite actions on the github docs](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action).

- `actions/setup` This installs dependencies and sets up the project configs.
- `actions/lint` This runs the linters for CSS, JS, and PHP
- `actions/test-php` This runs the php unit tests

They are set up as separate actions to mix and match in projects — in case any given project needs more setup steps before tests can be run, for example.

The scripts assume a few things about a project:

1. The project uses composer, with `wporg-repo-tools`, so that `composer exec update-configs` will work.
2. The project uses yarn or npm and at least one workspace for the theme.
3. Optionally, there is an `.nvmrc`.

The commands in the actions assume a few standard scripts are available. 

The parent project needs:

- `setup:tools` for setup action: set up the configs for dev tools. The action installs dependencies first, so in a fresh local clone run `composer install` and `yarn` (or `npm install`) before `setup:tools`.
- `lint:php` for lint action: run phpcs across the appropriate files
- `wp-env` for test-php action: map to a wp-env instance
- `test:php` for test-php action: run phpunit tests

All workspace projects need:

- `build` for setup action
- `lint:css` for lint action
- `lint:js` for lint action

## Usage

These are used just like published actions, except you need to use the path to the containing folder since there are multiple actions in this repo.

For example, to run the PHP Unit Tests action, add this to your workflow.

```yml
- name: Test
  uses: WordPress/wporg-repo-tools/.github/actions/test-php
```

The setup action accepts a few inputs. `token` is required for composer to install the dependencies (the secrets are not passed through otherwise). `php-version` defaults to `8.4` (the project minimum) and can be overridden to test against newer PHP versions; the same input is also available on the `i18n` action.

```yml
- name: Setup
  uses: WordPress/wporg-repo-tools/.github/actions/setup
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    php-version: "8.4"
```

### Fast linting

`lint` doesn't need `setup` first. On its own, it installs only what linting needs: Node dependencies (without install scripts unless `build` is on) and Composer dependencies, both restored from caches keyed on the lockfiles. On a cache hit a lint run takes seconds rather than minutes, so a lint workflow only needs:

```yml
steps:
  - uses: actions/checkout@v4
  - uses: WordPress/wporg-repo-tools/.github/actions/lint@trunk
    with:
      text-domain: wporg
      build: true
```

`build: true` also runs each workspace's `build` alongside the linters, so a pull request that breaks the build still fails; without `setup`, nothing else builds before merge. `text-domain` is required in this mode: the configs are generated with `update-configs` directly, since a project's `setup:tools` often also runs a full install. It also accepts `php-version` (default `8.4`) and `token` (default: the workflow's `GITHUB_TOKEN`) for that install. Each cache only applies when the project commits the lockfile for its package manager, and the Composer cache is skipped when `composer.json` uses a path repository. When `setup` has already run in the job, `lint` uses what it installed.

`setup`, `lint`, and `test-php` accept `packageManager`, which defaults to `auto` (selecting `npm` when `package-lock.json` is present without `yarn.lock`, otherwise `yarn`). You can also pass `yarn` or `npm` explicitly:

```yml
- name: Lint
  uses: WordPress/wporg-repo-tools/.github/actions/lint
  with:
    packageManager: npm
```
