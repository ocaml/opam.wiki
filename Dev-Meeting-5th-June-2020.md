# Agenda

- Review last week's blockers
  * beta checklist agreement (https://github.com/ocaml/opam/wiki/Release-2.1.0#to-beta)
  * opam-lock for @AltGr (on list below to discuss)
  * opam file format; who is releasing it?
- Spec Review
  * High level question: how to tie issues ("feature wish") to specs on the wiki
  * Lock file spec
  * Depext spec
  * Compiler spec
  * Recursive pinning spec
- New specs
  * https://github.com/ocaml/opam/issues/4212 - decide 2.1 story (tighten the switch invariant; change opam-repository; add a feature - relates to @dra27’s proposed poor man’s package parameters)
  * lint moving to a plugin for independent releases - create issue for pending specs?
    - @rjbou Lint: Just the plugin todo, everything is present in opam
    - @rjbou: Split opam lock specs (plugin import) / opam switch freeze lock specs (new feature)
  * multi-opam repo
    - @avsm started on this, will take it.
  * client mirroring spec also needed for CI team.
- Plugins:
  * user-setup moved to ocaml-opam; https://github.com/ocaml-opam/opam-user-setup/issues/40
