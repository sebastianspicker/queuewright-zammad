# Queuewright

> **Archived proof of concept.** This repository is no longer maintained and is provided "as is", without warranty or support. This project shows that a Zammad helpdesk configuration can be described, validated and planned offline as code with open-source software, so it can be reviewed before anyone changes a live system. **Alternatives:** [Zammad admin interface and REST API](https://docs.zammad.org/en/latest/api/intro.html), [zammad_py](https://pypi.org/project/zammad_py/). See [Alternatives](#alternatives).

Queuewright validates local JSON descriptions of Zammad configuration and
compiles deterministic symbolic plans for review. Queuewright Studio edits the
same model through a loopback-only browser application.

> _Claude was used to polish and proof-read the code and documentation of this repository._

<details>
<summary>Status and limitations</summary>

**Project status: archived proof of concept.** This project shows that a Zammad helpdesk
configuration can be described, validated and planned offline as code with open-source
software, so it can be reviewed before anyone changes a live system. It is no longer
maintained and is provided "as is". Review and test it before reuse; you are responsible
for adapting it to your needs. It does not apply configuration to a tenant.

**Disclaimer.** Plans, validation results and readiness labels are local design artifacts,
not deployment or compliance approval. Administrators must verify the intended tenant
behavior, permissions and operational consequences before implementing a design elsewhere.

</details>

The last state is `0.1.0-alpha.1`. File formats and Studio workflows are not stable.

Queuewright does not discover tenants, read credentials, make outbound
requests, or apply configuration. Plans, graphs, and `ready` states are local
design artifacts, not evidence of tenant changes.

## How it works

```mermaid
flowchart LR
  JSON[Local configuration descriptions] --> Validate[Offline validation]
  Validate --> Plan[Deterministic symbolic plan]
  Studio[Studio editor] --> JSON
  Plan --> Review[Administrator review]
  Fixtures[Fictional bundled data] --> Demo[Static Studio demo]
```

The [architecture guide](docs/ARCHITECTURE.md) shows what runs where, what
happens on `queuewright plan` and on a Studio edit, how projects and plans
relate, and where the code for each part lives.

CI checks Dependabot pull requests automatically; other builds and the Pages
demo require manual dispatch. Security dependency scans run automatically.
Tags and package publication remain manual; see [Releasing](RELEASING.md).

## Capabilities

- validate offline profile and desired-state bundles;
- compile dependency-ordered symbolic plans;
- import V1 Studio projects and migrate them to canonical Blueprint V2;
- edit, validate, and export local projects in Queuewright Studio;
- build a client-only Studio demo from bundled fictional data.

The repository also contains an isolated experimental connected-control
package. It supplies transport-injected primitives, not a live Zammad adapter.

## Requirements

- Python 3.11 or newer;
- Node.js 22.12 or newer and npm 10 or newer for Studio.

## Quick start

Run these commands from the repository root:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install '.[dev]'
npm --prefix studio-ui ci
.venv/bin/python -m queuewright self-test
```

Validate and compile the minimal bundled profile:

```bash
.venv/bin/python -m queuewright validate \
  queuewright/examples/minimal/profile.json
.venv/bin/python -m queuewright plan \
  queuewright/examples/minimal/profile.json
```

Use `--output /path/to/new-plan.json` with `plan` to write a new file. The
CLI refuses sensitive paths, input paths, non-JSON destinations, and existing
output files. See [Configuration](docs/CONFIGURATION.md) for bundle structure,
validation authority, and customization rules.

## Queuewright Studio

Start the API and frontend in separate terminals:

```bash
.venv/bin/python -m queuewright studio
```

```bash
npm --prefix studio-ui run dev
```

Open `http://127.0.0.1:5173`. The API listens on
`http://127.0.0.1:8765`. See the [Studio guide](docs/STUDIO.md) for the
runtime, project formats, local storage, endpoints, and static demo.

## Components

| Path | Purpose | Runtime and lifecycle | Documentation |
| --- | --- | --- | --- |
| `queuewright/` | Active contracts, configuration, planning, projects, CLI, and Studio API | Installable Python package; `queuewright.__all__` is the Python API | [Architecture](docs/ARCHITECTURE.md) |
| `queuewright_studio/` | Module-entry shim for `python -m queuewright_studio` | Removed at the first tagged release | [Studio guide](docs/STUDIO.md) |
| `studio-ui/` | Queuewright Studio browser client | Private Node package; developed and built independently | [Studio UI](studio-ui/README.md) |
| `experimental/connected_control/` | Transport-injected connected-control primitives | Separately installed experimental Python package | [Connected control](experimental/connected_control/README.md) |
| `queuewright/contracts/schemas/` | Packaged JSON document shapes | Consumed by the active package and external tooling | [Schema notes](queuewright/contracts/schemas/README.md) |
| `queuewright/examples/` | Packaged fictional profiles and projects | CLI inputs and Studio starter data | [Examples](queuewright/examples/README.md) |

The active Python dependency direction is
`contracts <- configuration <- planning <- projects <- studio`. Blueprint V2
is canonical; V1 remains a compatibility input. The
[architecture guide](docs/ARCHITECTURE.md) defines the full boundaries.

## Development and verification

The complete active-product gate is:

```bash
bash scripts/verify
```

It runs Ruff, architecture policy, Python self-tests, repository and ignore policy, Studio tests and builds
(the build type-checks), and Python package archive validation. It uses
`$PYTHON`, else `.venv/bin/python`, else `python3`. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the connected-control lane and focused
commands.

Contributor rules are in [CONTRIBUTING.md](CONTRIBUTING.md). Release and
security procedures are in [RELEASING.md](RELEASING.md) and
[SECURITY.md](SECURITY.md).

## Static demo

The [Studio demo](https://sebastianspicker.github.io/queuewright-zammad/) is a
client-only GitHub Pages build. It uses bundled fictional data and has no API,
persistence, tenant connection, or configuration-apply capability.

## Alternatives

These projects cover the same ground and are maintained.

| Project | What it is | Type | Link |
| --- | --- | --- | --- |
| Zammad admin interface and REST API | Configure Zammad directly, by hand or by script | built-in | [docs.zammad.org](https://docs.zammad.org/en/latest/api/intro.html) |
| zammad_py | Python client for the Zammad REST API | open source | [pypi.org](https://pypi.org/project/zammad_py/) |

## License

Queuewright is licensed under the [MIT License](LICENSE).
