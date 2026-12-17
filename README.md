# lovab-noscript-lint

lovab-noscript-lint exists because noscript lint on HTML pages kept going wrong in our scripts.

Noscript lint checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about noscript lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lovab-noscript-lint/releases) and [wiki](https://github.com/tahuq/lovab-noscript-lint/wiki)

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/lovab-noscript-lint
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lovab-noscript-lint sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N pages |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present.

## Example run

```
[WARN] lovab-noscript-lint page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] lovab-noscript-lint page=2 browsers repair broken markup differently than strict parser
[OK] lovab-noscript-lint page=3 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] lovab-noscript-lint page=4 inline event handlers block a strict content security policy
[FIXABLE] lovab-noscript-lint page=5 heading levels are often skipped, which hurts navigation for
[WARN] lovab-noscript-lint page=6 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
