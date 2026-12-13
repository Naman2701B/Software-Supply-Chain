# Python Rekor Monitor

[![CI](https://github.com/Naman2701B/Software-Supply-Chain/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Naman2701B/Software-Supply-Chain/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Naman2701B/Software-Supply-Chain/badge)](https://scorecard.dev/viewer/?uri=github.com/Naman2701B/Software-Supply-Chain)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18122/badge)](https://www.bestpractices.dev/projects/18122)

A command-line tool that verifies entries in [Sigstore's Rekor](https://docs.sigstore.dev/logging/overview/)
transparency log. It can:

- **Verify inclusion**: fetch a log entry by index, verify the artifact's signature
  against the signing certificate in the entry, and check the entry's Merkle
  inclusion proof.
- **Fetch the latest checkpoint**: print the log's current signed tree head.
- **Verify consistency**: confirm that an older checkpoint is consistent with the
  latest one, i.e. the log has only been appended to.

Built for NYU CS-GY 9223 Software Supply Chain Security.

## Installation

Install from PyPI (Python 3.10+):

```bash
pip install rekor-monitor-nb4180
```

This installs the `rekor-monitor` command.

### From source

Requires [Poetry](https://python-poetry.org/).

```bash
git clone https://github.com/Naman2701B/Software-Supply-Chain.git
cd Software-Supply-Chain
poetry install
```

## Usage

```bash
# Verify that a log entry is in Rekor and that its signature matches an artifact
rekor-monitor --inclusion <logIndex> --artifact artifact.md

# Print the latest checkpoint (add -d to also save it to checkpoint.json)
rekor-monitor -c

# Verify an older checkpoint is consistent with the latest one
rekor-monitor --consistency --tree-id <treeID> --tree-size <treeSize> --root-hash <rootHash>
```

Add `-d` / `--debug` to any command for verbose output. From a source checkout,
prefix the commands with `poetry run`.

### Signing an artifact

`artifact.md` is created with `scripts/create_artifact.py` and signed with
[cosign](https://docs.sigstore.dev/cosign/system_config/installation/), which
uploads the signature to Rekor:

```bash
python scripts/create_artifact.py <netid>
cosign sign-blob artifact.md --bundle artifact.bundle
```

`artifact.md` must stay byte-for-byte identical after signing, including its line
ending; `.gitattributes` stops git from converting it.

## Development

Install the dev tools with `poetry install` (they are in the `dev` dependency group),
then:

| Task | Command |
|------|---------|
| Format | `poetry run ruff format .` |
| Lint | `poetry run ruff check .` |
| Type check | `poetry run mypy src tests scripts` |
| Security scan (SAST) | `poetry run bandit -c pyproject.toml -r src scripts` |
| Tests + coverage | `poetry run pytest` |
| Build wheel + sdist | `poetry build` (output in `dist/`) |
| SBOM | see `.github/workflows/cd.yml` (generated from a venv with only the wheel installed) |

Tests run offline against Rekor responses recorded in `tests/data/`, and the run
fails if coverage drops below 75%.

### CI/CD

- **CI** (`.github/workflows/ci.yml`) runs on every pull request to `main` and every
  push to `main`: ruff format check, ruff lint, mypy, bandit, TruffleHog secret
  scanning, and pytest with coverage. Any failing step fails the run.
- **CD** (`.github/workflows/cd.yml`) runs when a `v*` tag is pushed. It checks the
  tag matches the version in `pyproject.toml`, builds the wheel and sdist with
  Poetry, generates a CycloneDX SBOM, attests the SBOM and build provenance with
  GitHub attestations (Sigstore), and publishes a GitHub release with all of it.
- **Scorecard** (`.github/workflows/scorecard.yml`) runs the OpenSSF Scorecard on
  pushes to `main` and weekly, and publishes the score for the badge.

To release: bump `version` in `pyproject.toml`, merge to `main`, then push a matching
tag, e.g. `git tag v0.1.1 && git push origin v0.1.1`.

Verify a release's SBOM attestation with the GitHub CLI:

```bash
gh attestation verify rekor_monitor_nb4180-<version>-py3-none-any.whl --repo Naman2701B/Software-Supply-Chain --predicate-type https://cyclonedx.org/bom
```

### Pre-commit secret scanning

Commits are scanned for secrets with [TruffleHog](https://github.com/trufflesecurity/trufflehog)
through [pre-commit](https://pre-commit.com/). Install both on your machine, then
enable the hook once per clone:

```bash
pre-commit install
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow and
[SECURITY.md](SECURITY.md) for reporting vulnerabilities.

## Project layout

```
src/rekor_monitor/main.py          CLI: inclusion, checkpoint and consistency commands
src/rekor_monitor/merkle_proof.py  RFC 6962 Merkle inclusion and consistency proofs
src/rekor_monitor/util.py          Certificate and signature helpers
scripts/create_artifact.py         Creates artifact.md (not shipped in the wheel)
tests/                             pytest suite and recorded Rekor fixtures (not shipped)
```

## License

[MIT](LICENSE)
