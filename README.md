# hejug

hejug is a TypeScript utility that inspects YAML documents for anchor count issues and returns a precise exit code.

hejug - anchor count for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/hejug/releases) and [wiki](https://github.com/gomyx/hejug/wiki)

## Running it

```sh
npx hejug sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a document can hold several streams separated by ---. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/hejug
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
hejug [pass] document #1: a document can hold several streams separated by ---
hejug [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hejug [note] document #3: tabs are not allowed for indentation, only spaces
hejug [repair] document #4: the Norway problem: unquoted NO, off and y become booleans u
hejug [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hejug [repair] document #6: anchors and aliases can expand exponentially (the billion la
hejug [repair] document #7: a document can hold several streams separated by ---
hejug [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hejug [pass] document #9: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
