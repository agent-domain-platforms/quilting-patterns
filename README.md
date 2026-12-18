# Check a quilt pattern cutting list and fabric yardage by size

Use the quilt yardage calculator with rectangular cutting rows and a fixed center panel. Resize one pattern grid and check the other size against its original table.

## How much fabric does the larger grid need?

The pattern lists 18 inches where 22½ are needed. Moving from 12 to 20 blocks requires 36 inches and preserves the other size. This example uses synthetic inputs.

[audit-wrong-yardage.json](examples/verified/quilting/sample/audit-wrong-yardage.json) · [kit.json](examples/verified/quilting/sample/kit.json) · [Check results](examples/verified/quilting/sample/workflow-result.json) · [How it works](examples/verified/quilting/README.md)

Recalculate cuts, assembly counts and purchases from a new quilt grid. Extract cutting rows from a text PDF with page and line evidence for review.

agent-domain-quilting 0.1.0a3 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/quilting/README.md) · [Agent guide](skills/quilt-cutting-list/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/quilting/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/version` is missing or differs from
`0.1.0a3`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/valid-original.json](packages/quilting/examples/valid-original.json) → quilt-pattern.json. Copy this two-size pattern byte for byte. Its dimensions are integer eighth-inches, and it serves as the reference for both commands.
- [examples/cuts-pipe.pdf](packages/quilting/examples/cuts-pipe.pdf) → cutting-list.pdf. Optional. Copy this upright text PDF only for the optional PDF review. It uses inch labels and explicit size IDs, and requires the installed quilting CLI with the PDF extra (.[pdf]).

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py quilting --plan
python tools/try_workflow.py quilting --verify examples/verified/quilting/sample
```

### Run from this source tree

With Python 3.12 and a trusted checkout, run these commands from its root. The first creates a new directory. All three run offline, without installing the package. Quilt PDF review needs the installed package.

```sh
python -I -S -B tools/try_workflow.py quilting --checkout --out local-quilting
python -I -S -B tools/try_workflow.py quilting --verify local-quilting
python -I -S -B tools/try_workflow.py quilting --summary local-quilting
```

To work on your own inputs, use `python -I -S -B tools/source_cli.py quilting --help` and check the [supported profile](packages/quilting/README.md).

### Repeat the workflow with the release archive

Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py quilting --out trial-quilting
python tools/try_workflow.py quilting --verify trial-quilting
python tools/try_workflow.py quilting --summary trial-quilting
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Try the included example

After installation, start at the root of this checkout.

```sh
cd packages/quilting
adp-quilting audit examples/wrong-yardage.json
```

Read the valid field and findings. The supplied table fails its fabric check.

## Existing-tool integration example

[Compare an Excel cutting list with the accepted kit in openpyxl](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/openpyxl-quilting/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/openpyxl-quilting) separately from this release snapshot.

## Supported inputs

- Structured rectangular quilt tables with two sizes, a fixed center panel and quarter-inch seams
- Strip cuts with explicit fabric width and direction
- Selected size and grid dimensions or supported text-based PDF cutting tables

## Compose operations

- Compare alternative column counts around a fixed center panel.
- Experimental. Compare cutting rows and purchase lengths at different usable fabric widths.
- Recalculate cuts, assembly counts and purchases from a new quilt grid.
- Experimental — Extract cutting rows from a text PDF with page and line evidence for review.
- Audit a cutting table and inspect individual findings even when the CLI exits successfully.
- Resize one size, validate and select the candidate, commit and verify the exported kit.

The [CLI reference and worked examples](packages/quilting/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/quilting/src/adp_quilting/capabilities.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/97a2e0eb0d74e0ac1db9382f36e0e327d1e75ee8/docs/tasks/quilting.md) describes release verification.

### Choose another workflow in these cases

- Scanned images, OCR or automatic approval of uncertain quantities
- Curves, motif matching or a global fabric nesting solution are required

## Install a verified release

Use Python 3.11 or newer in a fresh virtual environment.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_quilting-0.1.0a3-py3-none-any.whl
adp-quilting capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_quilting-0.1.0a3-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_quilting-0.1.0a3-py3-none-any.whl) | `b0477487b12e3c4b5d597b4070a2171da2e006289040347f402f21482c3dd5d8` |
| [agent_domain_quilting-0.1.0a3.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_quilting-0.1.0a3.tar.gz) | `8640311eb6c57652b297100d37230d31c5f129bd2f6d2be17e1f642b57410a12` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.10)

## Test this checkout

Use Python 3.11 or newer in a fresh virtual environment. Start at the root of the checkout.

```sh
cd packages/quilting
python -m pip install ".[test]"
python -m pytest -q
```

See the [package README](packages/quilting/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

Package code, capability data, tests and fixtures come from the tagged release. The [reviewed setup guide](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/19b845fbe2f8b7c17875456193a65ed743322352/packages/quilting/README.md) may contain later documentation fixes. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/quilting. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain quilting --output new-output-directory
```

The generated checkout is under quilting-patterns in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/quilting/THIRD_PARTY_NOTICES.md)
