# Agenda
  
- Review last week's blockers
  - (none)
- Opam workflow documentation
- Spec Review and Opam 2.2
  * Lock file spec
  * Depext spec
  * Compiler spec
- Discussion
  * Release scheduling

Present: @avsm @rjbou @altgr @patricoferris @dra27 @samoht @emillon

## Explore OCaml

@patricoferris presented initial work on a site to gather opam workflows. It is
a more dynamic approach than ocaml.org and recognises that tool workflows
evolve - @avsm proposes this eventually becomes explore.ocaml.org, but wants to
show the idea to opam-dev first before going out more widely.

notion.so provides a mechanism for defining workflows allowing articles to be
quickly cross-referenced. @samoht wondering if there's an API for it? @avsm -
on roadmap, but they do have a CSV+Markdown export function which could be
parsed in OCaml. @avsm hoping this can be used to aggregate the various blog
posts to a central site, rather than workflow documentation being a distributed
thing.

@dra27 liking the easier access to updating the content quickly (for new users)
- @avsm/@samoht concerned about risk of lock-in, but may well be halfway house
where content from ocaml.org can be moved over.  @AltGr says "awesome", @rjbou
gives approval. No negative feedback from opam-dev.

@avsm - next step will be to move this over to platform-dev (with Yann
Regis-Gianas/Théo Zimmerman/Antonin Décimo) and then wider discussion. Needs
HTML output first.

## opam 2.2

Four feature areas:
- Explicit dependencies
- Package parameters
- Layered switches
- Build environments

@avsm reported on a prototype opam-tools plugin. Works by maintaining a set of
"system" compilers inside `~/.opam` with a minor tweak to ocaml-system to
maintain `PATH`. It the creates a switch per compiler version which is used to
build and cache binaries for tools and the user simply has to run `opam tools`
and the binaries are copied - untracked - into the switch.

@AltGr experimented in the last week with hidden packages as an implementation
of the "explicit" dependencies - the change is completely transparent to opam
2.0. 

## compiler plugin

@emillon - plugin development going well. Working on some requests from Vincent
Laviron, in particular for reinstalling the compiler (so allowing `configure`
options to be altered and the reinstall specific parts of the compiler).

Question on how to update the switch when - say - the upstream PR branch is
deleted. @AltGr at present, when the package changes it is simply marked that
way, but the old SHA is not kept - this could be usefully extended for the
plugin. Should be possible to avoid the problem by pinning to the GitHub magic
"pull" refs.

## alpha2 blockers

@AltGr reviewing going well - should be ready by next week or the week after.

## OPAM_CLI_VERSION proposal

@dra27 proposed adopting Dune's `lang dune` style versioning for the opam CLI.
The idea is that you can either specify `OPAM_CLI_VERSION=2.1` or
`--cli-version=2.1`. @dra27 proposed adding the support for the option but with
no difference for 2.0 and 2.1 - @avsm suggests going further with it.

Benefits would be stability for CI and so forth and increased ability for
faster releases, since it should be easier to force upgrading.
