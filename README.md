# zahah

zahah validates JSON Web Tokens for alg diff and reports problems in a stable, sortable format.

Alg diff checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/zahah/releases) and [wiki](https://github.com/tahuq/zahah/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/zahah
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zahah sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

HS256 and RS256 confusion lets a public key be used as an HMAC secret. That alone justifies a check. Add the fact that base64url drops padding, so standard base64 decoders may fail.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Alg none must be rejected, or anyone can forge a token.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[FIXABLE] zahah token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] zahah token=2 base64url drops padding, so standard base64 decoders may fai
[OK] zahah token=3 clock skew between issuer and verifier needs a small leeway
[FIXABLE] zahah token=4 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zahah only handles alg diff for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
