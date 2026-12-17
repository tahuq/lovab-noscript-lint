# Using lovab-noscript-lint

This usage guide shows how to run lovab-noscript-lint on HTML pages, from a one-off noscript lint check to a step in a CI job.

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
