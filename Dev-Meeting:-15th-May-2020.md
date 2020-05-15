# 15th May Dev Meeting

## Agenda

- Report on actions progress from previous meeting
  * @avsm: creation of ocaml-opam org to move repos into
  * @avsm: creation of draft specs for opam 2.1
  * @rjbou: to check for missing issues on todo list
    * `best-effort` ui: display ignored packages
    * add a way to add lint via api (for camelus/opam-publsh, issue already opened on the latter)
  * @avsm dev reports
- Decision
 - labels for the project (https://github.com/ocaml/opam/labels).
- Discuss: security implications of https://github.com/ocaml/opam/pull/4166
  * fixed in https://github.com/ocaml/opam/pull/4197
- Decision: when to schedule issue cleanup and activate bot

Feature Dive:
- opam-depext spec: https://github.com/ocaml/opam/wiki/Spec:-opam-depext-integration

Find owners for these specs:
- opam-lock: opam team (#3734)
- subdir pins: @hnrgrgr/tezos team
- switch invariants: @dra27/@altgr (part of windows too)
- better switch creation for local compilers: comes with switch invariant, related to #3713 @lpw25, #3708 @avsm, and #3932 @vogler
