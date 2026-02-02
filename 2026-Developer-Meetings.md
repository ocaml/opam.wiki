**Next meeting: 19/01/2026 13:00 CET**

*Agenda*:
* Link: https://meet.jit.si/opam-dev-meeting
* look at new issues/PRs (ordered by ["Last updated"](https://github.com/ocaml/opam/issues?q=is%3Aopen%20sort%3Aupdated-desc)) in:
  * opam
  * opam-file-format
  * github.com/ocaml-opam/*
* discuss plans for a public meeting
* discuss how to handle the `next`/`3.0` branch
* triage old issues/PRs in the above listed repositories

## 2026-01-19

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6693](https://github.com/ocaml/opam/issues/6693) - **opam > 2.1 changes the timestamp on source files**:
  * #4823 changed OCaml code to perform some actions on files and directories, and this is affecting timestamps. They should be ketp.
* [#6440](https://github.com/ocaml/opam/issues/6440) - **Save disk space by only caching dev packages into the internal 'sources' directory**:
  * Kate finished the PRs, the tests need to be updated (promote)
  * Raja to review it
* [#6841](https://github.com/ocaml/opam/issues/6841) - **add license as a possible field for opam list**:
  * Kate reviewed, the PR need to be split : one for the doc (to be merged quickly), one for license addition
  * It highlighted the need to have a test for opam list.
* [#6842](https://github.com/ocaml/opam/issues/6842) - **Make tags more visible and explorable**:
  * [comment#6842](https://github.com/ocaml/opam/issues/6842#issuecomment-3750444241)
* [#6843](https://github.com/ocaml/opam/issues/6843) - **Multiple mingw architectures resolved with 0install**:
  * Kate will check that it is the same issue than [#6674](https://github.com/ocaml/opam/issues/6674)
* [opam2web#251](https://github.com/ocaml-opam/opam2web/issues/251) - **Tags discoverability**:
  * [comment#251](https://github.com/ocaml-opam/opam2web/issues/251#issuecomment-3836864962)
* [opam2web#252](https://github.com/ocaml-opam/opam2web/issues/252) - **lowercase opam where appropriate**:
  * [comment~252](https://github.com/ocaml-opam/opam2web/pull/252#issuecomment-3836901395)
  * Cleaning issue[opam2web#253](https://github.com/ocaml-opam/opam2web/issues/253)

## Security mail

Discussion about the mail of the OCaml Security Team

## 2026-01-12

_No meeting_

## 2026-01-05

_No meeting_