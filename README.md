# renovate-config

Open Waters' organisation-wide Renovate settings. Every repository in
`Open-Waters-Digital` extends [`default.json`](default.json), so a change here
reaches all of them on Renovate's next run, with no release and nothing to
copy.

## Using it

A repository's `renovate.json`:

```json
{
  "extends": ["github>Open-Waters-Digital/renovate-config"]
}
```

A repository that uses `@open-waters-digital/analytics` also extends that
package's own rules:

```json
{
  "extends": [
    "github>Open-Waters-Digital/renovate-config",
    "github>Open-Waters-Digital/analytics-contract//renovate/default"
  ]
}
```

Rules that concern only one repository go in that repository's `renovate.json`,
after the `extends`. Anything that would apply to more than one repository
belongs here instead.

## What goes where

| Setting                                                                  | Lives in                                                             | Why                                    |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------- | -------------------------------------- |
| Schedule, grouping, `mode`, the release-age wait, GitHub Packages access | Here                                                                 | True of every repository               |
| How one of our packages updates in its consumers                         | That package's repo, e.g. `analytics-contract/renovate/default.json` | Released with the package it describes |
| A rule for one repository                                                | That repository's `renovate.json`                                    | Nobody else needs it                   |

## What it sets, and why

- **`mode: "full"`.** Mend onboarded the organisation as "Scan Only", which
  runs Renovate silently: it scans and opens nothing. This is Mend's documented
  override, and it applies only to repositories that extend this file.
- **`minimumReleaseAge: "1 day"`** and **`internalChecksFilter: "strict"`.**
  pnpm 11 refuses to install anything published in the last day
  (`minimumReleaseAge`, 1440 minutes by default). Renovate waits as long, and
  opens nothing until the wait has passed, so its pull requests do not fail at
  install.
  Our own `@open-waters-digital/*` packages are exempt, in Renovate and in each
  repository's `minimumReleaseAgeExclude`: the wait guards against a third
  party's package being hijacked, and ours come from our own release workflow.
- **One weekly group** for third-party minor and patch updates, before 7am on
  Mondays, UK time. Majors are separate. Our own `@open-waters-digital/*`
  packages are never in the group, because each has its own rules.
- **The lockfile is rebuilt weekly** (`lockFileMaintenance`), in the same
  Monday slot. Renovate's security pull requests only change packages named
  in `package.json`; a vulnerable package that one of ours pulls in is fixed
  only when the lockfile is rebuilt. Dependabot security updates are off for
  the organisation, so this is the only thing that does it. Where a parent's
  range rules the fix out, add a pnpm `overrides` entry in that repository.
- **Majors wait for a tick.** Every major update is listed on the Dependency
  Dashboard and opens only when someone ticks it. That is one policy for
  Postgres, TypeScript, graphql and every future major, rather than a rule per
  package.
- **Payload in its own group.** Payload and `@payloadcms/*` updates get their
  own pull request in any repository that uses them, because an update can
  change the schema a deploy migrates. It comes after the weekly group, so it
  takes precedence, and matches nothing elsewhere.
- **GitHub Packages access**, through the organisation secret
  `GITHUB_PACKAGES_TOKEN` in the Mend app: a classic GitHub token with
  `read:packages` only.
- **`platformAutomerge`**, so a pull request a preset marks for automerge is
  merged by GitHub once its checks pass.

## Compatibility is pnpm's job

Renovate looks at each dependency on its own, so it will suggest a version
another package cannot use: graphql 17 while Payload requires graphql 16, for
example. Each repository sets `strictPeerDependencies: true` in its
`pnpm-workspace.yaml`, so pnpm refuses such a combination, and the pull
request fails with the reason stated. An upstream package whose peer range is
simply out of date gets a recorded exception under `peerDependencyRules` in
that repository, with a note on when to remove it. Run `pnpm peers check` to
see where a repository stands.

## Changing it

Every repository reads this file on every run, so a mistake breaks Renovate
everywhere at once. The **Validate** workflow runs Renovate's config validator
on every push and pull request. Run it locally before pushing:

```sh
npx --package renovate renovate-config-validator default.json renovate.json
```

## Access

The Renovate GitHub App must have access to this repository. Every
repository's config reads `default.json` from here, and without access
Renovate reports a preset error on each of them.
