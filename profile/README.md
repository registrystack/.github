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
authoritative records and share the facts services need**. Build a registry or
use an existing source to give a signed answer to a specific question. Your
organization controls the records and who can access them.

## Choose the component for your task

| Component | What it helps you do | Try it |
| --- | --- | --- |
| **Base Registry Engine** | Build a writable registry from a declared data model, with PostgreSQL storage, a REST API, access controls, revision history, and audit records. | [Create and query your first registry](https://docs.registrystack.org/tutorials/first-breg/) |
| **Registry Evidence** | Answer predefined questions using authoritative sources and return signed, minimum-disclosure assertions. A service can check adult status without receiving a name or date of birth. | [Get your first signed assertion](https://docs.registrystack.org/tutorials/first-evidence-assertion/) |

Use these components independently or connect them through explicit
configuration. Registry Evidence can use Base Registry Engine as a source and
keeps its own authorization rules.

A licensing office could use **Registry Document Generation** to create a PDF
license, **Registry Notifications** to tell the applicant it's ready, and
**Registry Booking** to reserve a pickup time. These are development names.
Use the names and commands in the
[documentation for your release](https://docs.registrystack.org/).

## Publication and Discovery

Both components are free to use. You can use either one independently.

- [Registry Manifest](https://docs.registrystack.org/products/registry-manifest/)
  is a publishing toolkit. Describe your services and datasets, check the
  descriptions offline, and publish them as static files.
- [Registry Discovery](https://docs.registrystack.org/start/discovery/)
  is a building block that helps applications find providers. It indexes
  descriptions from sources you approve, including DCAT 3 JSON-LD files
  prepared without Manifest. A match grants no access to the provider's data.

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
