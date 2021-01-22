# Agenda

- opam 2.0.8
  + 4.12 status (check with beta1)
  + Any other blockers?
- New issues
  + `opam config var` - https://github.com/ocaml/opam/issues/4503
    - @dra27 proposes fixing tools (either to use `opam var` or set `OPAMCLI`)
    - Because of `opam config var` in editor configurations, restore that specific command
  + https://github.com/ocaml/opam/issues/4505 - recursive treatment of `--locked`
  + https://github.com/ocaml/opam/issues/4507 - user surprise at `opam install .` vs `opam reinstall .`
- opam 2.1 rc (check-list)
  + opam-file-format ready
    + https://github.com/ocaml/opam-file-format/pull/32
    + https://github.com/ocaml/opam-file-format/issues/25
    + https://github.com/ocaml/opam/issues/4394
  + ocaml-mccs ready
    + https://github.com/AltGr/ocaml-mccs/pull/26
    + https://github.com/AltGr/ocaml-mccs/pull/30
    + https://github.com/AltGr/ocaml-mccs/pull/28
    + https://github.com/AltGr/ocaml-mccs/issues/31
    + Have we previously discussed moving ocaml-mccs to ocaml-opam org?
  + opam-publish / dune-release / camelus using opam 2.1
  + cold compiler and src_exts up-to-date
  + Documentation up-to-date
  + Regenerate graph of users, verify that opam 1.2.2 is fully EOL (@AltGr - already done?)
  + User thumbs up on beta for features - not sure of the list at the moment (I think it may now be empty?)
  + opam-lib users happy: opam-publish, dune-release, opam-depext (plugin), camelus, **OTHERS**?
  + opam tools users happy: merlin, ocp-browser, tuareg, mirage, opam-user-setup, **OTHERS**?