# bidama-utsushi

utsushi (写し): a transcription — a part of a repository's history shown as a history of its own: a lens (`sub`, `prefix`, `chain`, disjoint `compose`) picks the part and `project` writes each commit again over it, author, committer and message unchanged, so the commit ids equal Josh's (`docs/UTSUSHI.md`)

utsushi (写し): a blue bidama: a transcription — a part of a repository's history shown as a history of its own

## Use

In a project's Bluefile:

```
source("bidama-utsushi", "github:pleme-io/bidama-utsushi", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("utsushi", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/utsushi/utsushi.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/utsushi` with its history.
