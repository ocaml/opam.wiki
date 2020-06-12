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

# Notes

Present: @dra27 @rjbou @avsm @altgr @emillon @samoht. Notes by @dra27 edited by @avsm

- Beta checklist looking fine
- opam-file-format release still needed

## Review of Specs

### opam-lock

Not at consensus on the feature. Pull the feature for now? @AltGr - the support
is already baked into 2.0, the UI is in the plugin and so can be pulled out.
@AltGr proposed partial solution where the solver is used but the solution
given is checked against the lockfile - with a warning that what has happened
in the switch has deviated from the lockfile. @samoht - better than nothing,
but not brilliant that there would be systemic warnings, e.g. for osx users in
the irmin use-case. @avsm support is in 2.0 but it's not widely in use (?)

@samoht - can the plugin work with 2.1 if the builtin command is disabled?
@AltGr - the feature is implemented in two parts. Creating lockfiles prior to
2.1 was done using the plugin; using the lockfiles has always been part of 2.0

@avsm - just commenting out the CLI integration should work?

@rjbou - two different features. The existing feature works to freeze an
existing switch - the lockfile spec is new.

@avsm - uncouple viewing the CLI commands as features themselves.

@dra27/@samoht - not clear why the freezing existing switch isn't a subset of
the spec - i.e. why you'd choose to freeze an existing switch if you have the
ability to create general lockfiles.

@samoht - regressing the workflow of the plugin is not a problem (i.e. the fact
that the plugin supported altering existing switches doesn't matter)

@AltGr - could possibly look at the incremental version. So the decisions on
variables are recorded in the lockfile and on subsequent invocations of the
lockfile where those variables change then the lockfile is updated with the new
information.

@samoht - until the spec is finalised, can leave the feature as it is.

@AltGr - at present, lockfiles are only _used_ when `--locked` passed to `opam
switch create`. One of the considerations was whether using the lockfile should
become the default in 2.1.

@avsm - come back to defining the three use-cases. One further week on the
spec. @dra27 - Dune's Travis CI may well be a good candidate for using the
lockfile.

### opam-depext

@avsm - looking ready for committing to. Looks like (certainly on macOS) that
`opam update` will be slower, so let's ensure that's documented. The issue on
macOS is simply that `brew` is slow.

@AltGr - any command which needs to know what's available on the system will
poll the package manager.

@dra27 - there must be OS package-manager-specific ways of detecting whether
anything's changed since last time (e.g. `brew` must write to something if it's
updated what's installed) as a fast way of determining if the full poll is
required.

@AltGr - good idea, not critical for release, therefore. @avsm - indeed, as
long as it's not dreadful, speed doesn't have to be a blocker.

@samoht - concern to ensure that the system packages don't get removed by
proposed solutions. @AltGr - indeed, there's been an issue on the tracker with
confusion over the new CLI.

Final decision on this spec in two weeks.

## Compiler development

@emillon - next step is to produce a plug-in (a la ocaml-compiler-conf) which
wraps the required commands for experimenting. Work on plugin has started.

@avsm - will the plug-in potentially be able to support both opam 2.0 and opam
2.1.

Issue at the moment determining the version (existing +trunk packages just
download a tarball).

@dra27 - ensure that 2.1 has the required features (even hidden, or with
workarounds) to ensure that plugin can do it.

@avsm - after a quick and dirty plugin to prototype the workflow with aim of
ensuring what's blocking 2.1. Also good to be able to test the plugin against
other repos - e.g. against multicore ocaml PRs.

Commit the support for the plugin for 2.1 (i.e. opam 2.1 should have the
necessary features for the plugin to work).

@avsm to move committed specs to be a project (so that issues can be tracked
against them).

Final decision on this spec in two weeks. Focus specifically on being able to
handle the in-place compiler.

### recursive-pin / multi-repo

@samoht - basic usecases are defined, working on refining the text.

@avsm - concerned with `opam install . --recursive` - issue is that you don't
have control on disabling how this goes (e.g. with broken packages). @samoht -
current control is too limited, might want to be able to have some kind of
filter added?

@avsm - in 2.1 feature, having had `opam install .` pin everything, how do you
unpin. @samoht - workflow doesn't necessary need this, you use it to get the
dependencies and then `dune build`

@dra27 - concerned that this is a feature which is expected. @samoht - fairly
sure that this is close enough to be fine; it's just ensuring that the
work-flows are suitably refined.

Final decision on this spec in two weeks.

### switch invariants

ocaml/opam#4212 needs to be checked.

@AltGr polishing the spec for next week to add patch version upgrade usecases
and system compiler changes.

## Other things

- @dra27 hoping to pick up Cygwin/opam-repository-mingw depext things next week
- @emillon looking into ocamlformat integration for opam-user-setup
- @avsm fixing the gcc10 issue in opam-repo before installing the Dockerfile
  with a new base image.

