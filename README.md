# powuk

Use powuk when you want part watch on media types to fail loudly in CI instead of quietly in production.

Part watch checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about part watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/powuk/releases) and [wiki](https://github.com/tahuq/powuk/wiki)

## Setup

```sh
npm install github:tahuq/powuk
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx powuk sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, browsers sniff content and may ignore a declared type unless nosniff is set.

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.
- Type and subtype are case-insensitive, parameter values may not be.
- File extensions map to types differently across operating systems.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems.

## Example run

```
[OK] powuk type=1 application/octet-stream is the safe default for unknown bin
[OK] powuk type=2 browsers sniff content and may ignore a declared type unless
[WARN] powuk type=3 parameters like charset are part of the media type and chang
[OK] powuk type=4 multipart boundaries must not appear inside any part body
[OK] powuk type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] powuk type=6 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
