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

## Notes

- Folding `the ocaml-option-*` packages into ocaml-base-compiler. @kit-ty-kate - concerned potentially at ocaml-option-vanilla not being default. Let's discuss further on a PR.

- Using `4.13.trunk` - @AltGr should be double-checked just in case the letters are treated separately. @kit-ty-kate - the version numbers do work.

- For `ocaml-src.4.13+trunk`, @kit-ty-kate - what would happen if you wanted to use the dev branch after 4.13.0 is released? @dra27 - surely that wouldn't be needed for this package, though; the package is there so that there's one for the release.

- OK to merge the 2020 Dev Meetings into a single page? The only downside would be the loss of linking. @rjbou - use a 2021 page straight away; @dra27 - with anchors for the dates.