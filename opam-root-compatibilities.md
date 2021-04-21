Discussion around #4636

## Context
On versions and fields: for a long moment we had `opam-version` related to the opam version (`opam-version: "2.0"` package files needed at least opam version 2.0). Since [`2.1.0~alpha`](https://github.com/rjbou/opam/commit/fb412341ef3953feb5807dadcbf45b4292260327), `opam-version` was introduced in all opam files and took the meaning of  *format version*, the syntax of the opam file (package, repo, config, all). But for root config file, it kept the [double meaning](https://github.com/ocaml/opam/blob/master/src/format/opamFile.ml#L1173) of *format version* and opam root version.

On 2.1 there was new fields (depext) in the config root file, so the *format version* bumped, and opam root version (#4266/#4280). It resulted in a root format upgrade operation. To ease this operation, a on-the-fly mechanism was introduced in #4314: for soft upgrade do them without user confirmation, and don't take a write lock on opam root (on-the-fly upgrade).

## What we want
These mechanisms ease the use of a new binary with an old opam root. In the other way, opam directly fails. So with this new field we want to ease the reading of an opam root newer than the binary or library.

## How