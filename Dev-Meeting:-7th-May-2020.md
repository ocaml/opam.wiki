# Opam Dev Meeting (7th May 2020)

## Agenda

- Labelling issues for release; what is our convention? Is the milestone in sync?
- Labelling priority issues (e.g. from opam-repository team)
- What known issues are missing and need to be filed (such as verbose output from solver)
- What's missing from our CI matrix? 
  - Use FreeBSD Cirrus/Travis support?
- Take decisions on outstanding issues:
  - what to do about opam depext changing semantics from 2.0 to 2.1
  - `opam install` behaviour with default lockfiles.
  - opam binary installer not installing opam-installer.
  - [#4097](https://github.com/ocaml/opam/pull/4097) - can we bump the deps to a modern compiler and use an ocaml-secondary-compiler to build opam as with dune.
- Progress reports on the [2.1.0 release checklist](https://github.com/ocaml/opam/wiki/Release-2.1.0) from everyone.
- If there is time: general issue tracker sweep (defer to next meeting if not).