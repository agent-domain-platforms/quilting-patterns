# Check a quilt pattern cutting list and fabric yardage by size

Audit a structured quilt pattern before cutting fabric. Compare piece counts, finished dimensions and strip yardage across sizes with a local Python CLI. In the included example, a purchase of 18 inches falls short of the required 22½ inches.

agent-domain-quilting 0.1.0a1 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

## Try the included example

After installation, start at the root of this checkout.

```sh
cd packages/quilting
adp-quilting audit examples/wrong-yardage.json
```

Read the valid field and findings. The supplied table fails its fabric check.

## Supported inputs

- Structured rectangular quilt tables with two sizes, a fixed center panel and quarter-inch seams
- Strip cuts with explicit fabric width and direction

## Compose operations

- Audit a cutting table and inspect individual findings even when the CLI exits successfully.
- Resize one size, validate and select the candidate, commit and verify the exported kit.

The [CLI reference and worked examples](packages/quilting/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/quilting/src/adp_quilting/capabilities.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/a17a11d8a16fa0d82dbd6ec70ff1261b13236445/docs/tasks/quilting.md) describes release verification.

### Choose another workflow in these cases

- A pattern PDF or an image needs extraction
- Curves, motif matching or a global fabric nesting solution are required

## Install a verified release

Use Python 3.11 or newer in a fresh virtual environment.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_quilting-0.1.0a1-py3-none-any.whl
adp-quilting capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_quilting-0.1.0a1-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/agent_domain_quilting-0.1.0a1-py3-none-any.whl) | `ef5b052b5405351eeb7905fcb3085aecff3d122150b336e522eb0390d16a0147` |
| [agent_domain_quilting-0.1.0a1.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/agent_domain_quilting-0.1.0a1.tar.gz) | `75dfa85219768ed40faf0cc4488cb263862846043a9560c69fc21264d126d6ce` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.7)

## Test this checkout

Use Python 3.11 or newer in a fresh virtual environment. Start at the root of the checkout.

```sh
cd packages/quilting
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/quilting/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/quilting. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain quilting --output new-output-directory
```

The generated checkout is under quilting-patterns in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/quilting/THIRD_PARTY_NOTICES.md)
