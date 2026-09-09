<p align="center">
  <img src="https://raw.githubusercontent.com/registrystack/.github/main/profile/assets/registry-stack-banner.svg" alt="Registry Stack. Maintain records. Share agreed facts." width="100%">
</p>

<p align="center">
  <a href="https://registrystack.org/">Website</a> ·
  <a href="https://docs.registrystack.org/">Documentation</a> ·
  <a href="https://github.com/registrystack/registry-stack">Source code</a> ·
  <a href="https://github.com/registrystack/registry-stack/releases">Releases</a>
</p>

Registry Stack is **open-source software for institutions that maintain
authoritative records and share the facts services need**. Build a registry,
provide a signed answer to a defined question, or offer selected data from an
existing source. Your organization controls the records and who can access them.

## Choose the component for your task

| Component | What it helps you do | Try it |
| --- | --- | --- |
| **Base Registry Engine** | Build a writable registry from a declared data model, with PostgreSQL storage, a REST API, access controls, revision history, and audit records. | [Create and query your first registry](https://docs.registrystack.org/dev/tutorials/first-breg/) |
| **Evidence Gateway** | Answer predefined questions using authoritative sources and return signed, minimum-disclosure assertions. A service can check adult status without receiving a name or date of birth. | [Get your first signed assertion](https://docs.registrystack.org/dev/start/evidence-quickstart/) |
| **Registry Relay** | Expose selected, protected read-only data from an existing SQLite source. | [Publish a governed registry API](https://docs.registrystack.org/dev/tutorials/publish-governed-sqlite-registry/) |

Use these components independently or connect them through explicit
configuration. Evidence Gateway can use Base Registry Engine or Registry Relay
as a source and keeps its own authorization.

**Registry Discovery** helps publish an approved index of providers.
**Registry Manifest** describes what a registry exposes through portable
metadata. Explore all five products in the
[technical documentation](https://docs.registrystack.org/).

## Explore the repositories

| Repository | What you will find |
| --- | --- |
| [registry-stack](https://github.com/registrystack/registry-stack) | Core products, command-line tools, Node.js and Python clients, documentation, and releases. |
| [openfn-language-registry-stack](https://github.com/registrystack/openfn-language-registry-stack) | OpenFn adaptors and a synthetic pilot for registration, reviewed corrections, and verified evidence. |
| [solmara-lab](https://github.com/registrystack/solmara-lab) | A fictional adopter lab exploring independently signed evidence from multiple authorities. |
| [registrystack-id](https://github.com/registrystack/registrystack-id) | The publisher for stable identifiers, schemas, vocabularies, and response profiles at [id.registrystack.org](https://id.registrystack.org/). |

## Evaluate, contribute, or get help

- **Explore the fit:** see [product choices and use cases](https://registrystack.org/).
- **Run a technical evaluation:** follow a tutorial above and use matching
  [release artifacts](https://github.com/registrystack/registry-stack/releases)
  and documentation.
- **Contribute or ask a question:** read the
  [contribution guide](https://github.com/registrystack/registry-stack/blob/main/CONTRIBUTING.md)
  or open an [issue](https://github.com/registrystack/registry-stack/issues).
- **Report a vulnerability:** follow the
  [security policy](https://github.com/registrystack/registry-stack/blob/main/SECURITY.md)
  and report it privately.

Registry Stack is **pre-1.0 Beta software for self-hosted institutional pilots**.
APIs and deployment contracts may change. The core software is
[Apache-2.0 licensed](https://github.com/registrystack/registry-stack/blob/main/LICENSE)
and follows a maintainer-led governance model.
