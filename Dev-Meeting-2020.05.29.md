# Agenda

- Review last week's blockers
  * Dockerfile for @avsm
  * Release checklist for @rjbou
  * opam-lock for @AltGr (on list below to discuss)
- Spec Review
  * Lock file spec
  * Compiler spec
  * Depext spec
  * Recursive pinning spec
- New specs
  * lint moving to a plugin for independent releases
- Platform
  * @MisterDa is working on Windows compilation
  * opam build: shift to 4.08 minimum and refresh build for dune build support
  * Also for Windows https://github.com/ocaml/opam/pull/4137

# Detailed Notes
​
Attendees: @samoht @rjbou @altgr @dra27 @avsm @emillon

## Blockers
- @AltGr @avsm - opam.ocaml.org Dockerfile nearly ready; expecting to have something ready today. **Edit: in fact, the test run completed and passed during the meeting**
- @rjbou - only remaining tasks on the alpha->beta switch is CI; other tasks need adding? Tasks should be added on https://github.com/ocaml/opam/wiki/Release-2.1.0. @avsm specs need to be finalised - so that's the main item before we can progress to beta. @rjbou suggests adding a checklist of the specs to the 2.1.0 release page; all agree that would be very useful.
​
## Specs
​
@avsm Generally note that specs are about user workflows, rather than features (so, for example, compiler pinning and switch invariants overlap in terms of implementation). @samoht notes users will care about how to install a system compiler (and that that hasn't changed) rather than that they're using the new advanced feature of switch invariants.
​
### [opam-lock](https://github.com/ocaml/opam/wiki/Spec-for-opam-lock-integration)
​
- @AltGr - not sure exactly what we want to have working for 2.1.
- @avsm - Architectural idea is that `opam lock` should do the complete solving stage and so that when the lockfile is used all that is done is evaluating variables (`os`, `arch`, etc.).
- @AltGr - at present, the solver would be used during installation as normal (e.g. to identify existing packages which need to be removed). @avsm Could the lockfile encode the order of installation for example? @AltGr - actually, the external solver could be skipped, but the Dose SAT part of the solver (which checks the validity of the solution).
- @avsm feature should be constrained in 2.1 to be used for a fresh switch, with relaxation lifted later. @samoht The lockfile includes the universe of required opam packages, so this should allow the switch to be installed without needing opam-repository. @rjbou - isn't this just `opam switch export`. @samoht - not quite, this wants to be able to be resolved for the `arch`, `os`, etc
- @avsm 2 use cases for the lock - getting started on a project, so empty switch and similarly for CI.

- @rjbou not clear how to generate the action graph without the solver - @avsm similarly, can't that be lifted into the lockfile. @rjbou/@AltGr - isn't this a new feature completely? Potentially similar to `opam-bundle` (although that similarly doesn't have the multi-os support, etc.)
​ 
- @avsm - all the other suggestions are 80% of the featured workflow that users need. At present the other solutions are all experimental plugins, so now is the point to get the 100% feature correct as it moves into opam.  Thats why the spec description of user workflows is so important.

- @dra27 noted that being able to use the lockfile in an existing would _then_ be the point to use the solver. The lockfile is in fact a series of locked actions rather than locked packages. @samoht - not convinced that anyone would ever want to use lockfile in an existing switch. @dra27 indeed - point is that the solver then comes in _after_ the lockfile. Resolution: spec for 2.1 is that lockfiles should be for empty switches only; possibility for installing in existing switches bumped to 2.2 (probably to be dropped, unless a user is found!).
​
- @avsm Issue with whether lockfiles should be in opam-repository - potentially only for packages which strictly install binaries only. @samoht - probably easier to keep it as lockfiles not in opam-repository. (@dra27 had a slight note-taking stack overflow here). @avsm  move this usecase as a note for 2.2 -- it's a corner case.
​
- @AltGr - locking the action is a lot of work on a basically new feature - is this appropriate for 2.1? Wondering whether the partial solution of checking that the lockfile works for a given set of a variables.
​- @avsm - not willing to have a feature in a major release which then changes in a subsequent release or doesn't match a spec. We need to release solutions to user workflows, not individual CLI features.
​
Conclusion: @AltGr to iterate back on the implementation with the two usecases in mind, and bring it back to the dev meeting.
​
### [Compiler spec](https://github.com/ocaml/opam/wiki/Spec-for-working-with-the-OCaml-compiler)
​
- @emillon introduced spec. @avsm on multicore, note instructions: https://github.com/ocaml-multicore/ocaml-multicore/blob/parallel_minor_gc/ocaml-variants.opam. @rjbou several PRs related to this to unbreak assume-built. This workflow is critical to the compiler dev team as well, so high priority for 2.1
​
- Beta/alpha releases of OCaml - @dra27 noting that there wants to be some kind of ocaml-specific opt-in. @avsm - possible use of `compiler` flag to indicate this? These are currently special cased in the opam file format (with a `compiler` flag) and so it is entirely appropriate to encode special logic in there for a good user experience.
​
- @AltGr - fairly sure that most of the required features are in-place for these use-cases. Next step is to expand the details of what the work-flows should be. So expanding the work-flows and then identifying the bugs in what's there at the moment.
​
@rjbou - other question is using a locally-built compiler as a system compiler. @avsm noting that th version wants to match up (e.g. a multicore compiler wants to be `ocaml-system.4.10.0+multicore`). @AltGr at present that's definitely not easy. Distinction for the spec is using a locally _installed_ vs locally _built_.
​
### [depext spec](https://github.com/ocaml/opam/wiki/Spec-for-opam-depext-integration)
​
- @avsm Fourth point for 2.1-beta adding in `--only-depexts` or equivalent option to install only the depexts.

- @avsm Also noting the deprecation of the depext plugin - so adding `opam depext` command which notes that it's deprecated and will go in opam 3.0. @AltGr - it's quite a lot of code to add to opam just to display that the workflow is deprecated. Wouldn't it be easier just to display the deprecation in the plugin. @dra27 users could be forced to switch with a warning that the plugin will artificially conflict with opam 3.0.
​
- So `opam depext` in 2.1 can display a note advising how to access the new feature and that `opam depext` will cease working in opam 3.0. The opam-depext plugin can display a warning _for all users_ (including 2.0 users) that opam-depext will not work in opam 3.0.
​
- @rjbou - looking into mariadb/mysql issue. @AltGr clarifying that the issue is that user has MySQL installed, but opam could select conf-mariadb and then uninstall MySQL.
​
### [multi-repo spec](https://github.com/ocaml/opam/wiki/Spec-for-opam-multi-packages-repo)
​
- `opam install .` everything gets pinned as wanted. Missing is `opam install . --deps-only` which would be used, for example, to set-up dune builds but this doesn't pin properly.
​
- @samoht fleshing out the use-cases to bring back to dev meeting next week.
​
### opam lint
​
- @avsm moving `opam lint` out to a plugin to make it easier to extend without needing an opam release.
- Consensus from all that this would be useful. 
​
> @rjbou > ~Before that add a way to add additional lints in opam lib. Main linting remains in opam~ everything is already here for

## Repository moving

- @avsm moving main repos to ocaml-opam today
- @AltGr to move Camelus.

## Minimum OCaml version to build 2.1

- No objection to 4.08.1
- @avsm @dra27 to work with @misterda to get opam master branch compiling with modern dune and refreshed depexts. make cold needs to be updated to 4.10.0
