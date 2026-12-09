# SaferICO security scan — GitHub Action

Run the 201-detector SaferICO audit on every commit and every pull request.
**Your source never leaves the runner:** the detector engine is downloaded and
executed inside your own job. What is posted back to SaferICO is a count per
severity and a list of rule ids — never the code, never the evidence strings
(those quote your source, so they stay in the SARIF file and the job summary).

## Which one do you want?

There are two ways to run the same 201 detectors in CI, and the difference is
not the scanner — it is whether the run is tied to an account.

| | **This Action** | **`npx saferico`** |
| --- | --- | --- |
| API key | required | **none** |
| Plan | AI Agents and above | **free** |
| Detectors | 201 | 201 — the same engine |
| Source leaves the runner | no | no |
| SARIF for code scanning | yes | yes |
| Comment on the pull request | **yes**, kept updated | no |
| Run history on your dashboard | **yes** | no |
| Pin an engine version | no — always newest | **yes**, `--engine-version` |

If you want a security gate and nothing else, use the CLI — it is free and needs
no account:

```yaml
- run: npx saferico scan ./contracts --fail-on high --sarif saferico.sarif
```

Use this Action when you want the run recorded against your account, and a
result comment that updates itself on the pull request.

## Usage

```yaml
name: Security
on: [push, pull_request]

permissions:
  contents: read
  pull-requests: write        # required for the PR comment
  security-events: write      # only if you upload the SARIF below

jobs:
  saferico:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: SaferICO/scan-action@v1
        with:
          api-key: ${{ secrets.SAFERICO_API_KEY }}
          path: contracts
          fail-on: high
          sarif: saferico.sarif

      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: saferico.sarif
```

`if: always()` matters: without it a failed gate skips the upload and the
findings never reach the Security tab — which is the moment you most want them.

## Inputs

| input | default | what it does |
|---|---|---|
| `api-key` | *required* | Your SaferICO key. Account → API keys. Store it as a secret. |
| `path` | `.` | Where to look for `.sol` files. |
| `fail-on` | `high` | `critical` · `high` · `medium` · `low` · `none` |
| `sarif` | *(off)* | Write SARIF here for GitHub code scanning. |
| `max-files` | `400` | Stop after this many files. |
| `exclude` | *(none)* | Extra comma-separated globs, on top of the built-in skips. |
| `comment-on-pr` | `true` | Post one comment and keep editing it. Never appends. |
| `github-token` | `github.token` | Used only for that comment. |

## Outputs

`verdict` · `critical` · `high` · `medium` · `low` · `findings`

```yaml
- id: scan
  uses: SaferICO/scan-action@v1
  with: { api-key: ${{ secrets.SAFERICO_API_KEY }} }
- run: echo "critical=${{ steps.scan.outputs.critical }}"
```

## Exit codes

| code | meaning |
|---|---|
| `0` | clean, or findings below the gate |
| `1` | the gate was crossed — the build should fail |
| `2` | the scan **could not run** (no key, wrong plan, no files, network) |

`1` and `2` are deliberately distinct. "We found a critical bug" and "the
scanner never ran" must never look the same to a pipeline, because the second
one silently turns your security gate off.

## Notes

- **A pull request from a fork gets a read-only token.** GitHub does this by
  design, so the comment step logs a 403 and moves on. The scan still runs and
  the gate still applies. Use `pull_request_target` only if you have read what
  it exposes.
- **The scan is not a proof.** A clean run means nothing surfaced in what was
  tested. See the limits on <https://saferico.com/security-suite>.

## Without the Action

The Action is a convenience. This is the whole thing:

```yaml
- run: curl -fsSL https://saferico.com/sfi-ci.mjs -o sfi-ci.mjs && node sfi-ci.mjs
  env:
    SAFERICO_API_KEY: ${{ secrets.SAFERICO_API_KEY }}
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

And without an account at all:

```yaml
- run: npx saferico scan ./contracts --fail-on high
```

## Security

Found a vulnerability in this Action or in the scanner? Email
support@saferico.com with **SECURITY** in the subject. Please do not open a
public issue for it.

## Licence

MIT — see [LICENSE](LICENSE). The detector engine the Action downloads is not
covered by it; it remains the property of SaferICO under the terms at
<https://saferico.com/terms>.
