# Agenda

- opam-repository package naming
    + https://github.com/ocaml/opam-repository/pull/18229 - introduce `ocaml-src.4.13+trunk`.
    + ocaml-variants "trunk" packages - renaming to drop the patch number (e.g. `ocaml-variants.4.13.trunk`)
    + Merging ocaml-variants.4.13.0+options and ocaml-base-compiler.4.13.0
        - Any downsides?
        - Any reason not to do this for 4.12.0 (we can keep the +options package for compatibility)
        - This is useful for pinning

- Issues (which might affect 2.1.0~rc)
    + https://github.com/ocaml/opam/issues/4586
    + https://github.com/ocaml/opam/issues/4578 - 2.1.1?
    + https://github.com/ocaml/opam/issues/4558 - I'm still unclear on the _repro_ case for this between 2.0 and 2.1
    + https://github.com/ocaml/opam/issues/4557 - 2.1.1?
    + https://github.com/ocaml/opam/issues/4554

- 2.1.0~rc blockers
    + https://github.com/ocaml/opam/issues/4577
    + https://github.com/ocaml/opam/issues/4572 - @AltGr and @dra27 to go through later?
    + CLI versioning via environment variables (cf. https://github.com/ocaml/opam/pull/4581#issuecomment-791328762)

- RC checklist
    + https://github.com/ocaml/opam/wiki/Release-2.1.0#to-release-candidate
