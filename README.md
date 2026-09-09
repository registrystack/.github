# Registry Stack `.github`

This repository holds organization-level GitHub configuration for
[Registry Stack](https://github.com/registrystack):

- [`profile/README.md`](profile/README.md): the public organization profile
  shown at [github.com/registrystack](https://github.com/registrystack).
- [`profile/assets/`](profile/assets/): the profile banner and organization
  avatar, using the public website's civic-blue registry mark.
- Default community-health files (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`,
  `SECURITY.md`, `SUPPORT.md`): applied to any repository in the organization
  that does not define its own.
- [`.github/FUNDING.yml`](.github/FUNDING.yml): default funding links.

A repository that defines its own version of one of these files overrides the
organization default for that file. The product monorepo,
[`registry-stack`](https://github.com/registrystack/registry-stack), keeps its
own repository-specific versions.

## Profile assets

- `registry-stack-banner.svg`: accessible, self-contained profile banner.
- `registry-stack-icon.svg`: vector source of the existing website mark.
- `registry-stack-avatar.png`: the website's 512-pixel icon, used for the
  GitHub organization avatar.

The profile uses absolute asset URLs because GitHub renders it outside this
repository. Keep public product descriptions aligned with the maintained
product documentation. Organization settings, repository descriptions,
website links, topics, and pinned repositories are managed separately on
GitHub.
