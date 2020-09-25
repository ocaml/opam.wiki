Present: @dra27 @altgr @altgr @rjbou @etienne @avsm @Nathanreb

- welcome to @NathanReb
- Agenda
  - opam-monorepo
  - opam-compiler
  - opam-tools
- opam 2.1beta3
  - post dependencies and cycle with dev dependencies
  - opam-clean
  - memory tracking 
  - cli versioning actually doing 2.0 compat
- opam 2.1 point release
  - plugin for version tracking
- opam 2.2
  - hooks for opam-bin?

# opam-monorepo

@nathanreb: turning duniverse into an opam monorepo plugin. It generates an opam lockfile where all the deps are locked to a specific git ref.  it allows opam to efffectively skip the solving part and pick concrete versions. The plugin also allows all the sources to be fetched locally and built with a single dune build invocation.
It allows the full set of opam commands (remotes, pins etc) to be used, while supporting a monorepo plugin.

@samoht: very close to opam lock, but it doesnt use the packages from the local switch. instead it looks at the existing opam-repo (and switches) instead of the local packages.  So this is a complementary solution to the opam-lock.

@altgr: main difference is that opam-lock supposes that we have a working build environment and want to share it with someone else. the opam-monorepo creates a dev environment from the spec from scratch and offers the possibility to create a dune hierarchy.  How do you decide what to include in the duniverse?  (e.g. do not include ocaml itself).

@NathanReb: have a list of packages that are considered "virtual packages" (eg. ocaml or dune or base-*). Besides that everything gets pulled into the dependency tree.  The lock step only accepts packages that build with dune at the moment.  Used to allow this via `duniverse opam-install` but it is complex in the presence of cycles.

@Altgr: go down the route of analysing ...

@nathanreb: we could also snip out the dune requirement and pull the filtering logic more generally.
@AltGr: this should generate a re-usable opam file.
@avsm: can we fix the pin issue for 2.1?
@NathanReb: just a performance issue.
@rjbou: revisit next week.

@samoht think about the naming; we could fold in the lock part of `monorepo` to `opam-lock`. and opam source could be extended to work in parallel and remove the need for the separate plugin.
@emillon the name monorepo has little to do with its function.
@altgr this is more related to vendoring, so perhaps call it something related to that.
@altgr `opam source --deps` makes sense
@NathanReb its important to have the workflow in one place to solve the problem at hand and then generalise it. For now, its good to remain as a plugin.

# opam-compiler

- etienne has done a release!
- some of nathan's concerns from the previous item are shared with opam-compiler.
- plan: we will treat the workflow plugins as an experiment in opam 2.x, and keep an eye on what the community does with it.
- @avsm to forward to caml-devel

# opam-tools

 - not sure where the patches are for fdopen's fork to find out the windows rsync subpath bug. are local switches just broken in the cygwin fork?
 - dra27 could switch to robocopy instead which does differential copying
 - as a dev team, we need to switch to Windows for our primary platforms

 - @emillon: the goal is to provide fast switches and opam-tools is one way to achieve that.   what are the other techniques to make this happen? compiler support not there yet, binary rewriting as esy does.  Is there something we can do a little faster? 
 - @altgr - ocp-bin also exists. uses hooks which were also intended for use by conex.

- @avsm - let me ask on caml-devel about opinions about binary packages
- dra27 todo opam discussion
- @emillon even backporting the patch to ocaml-secondary-compiler could go a long way


# opam 2.1 beta3

- cli versioning actually doing 2.0 compat
  - cli interface is merged but doesnt do anything
  - dra27 has a todo list of things that have to be done - @rjbou to look at this. @dra27 to create an issue.

- post dependencies and cycle with dev dependencies
  - @emillon several slightly different problems.
  - first one is related to depext. We don't support dependency cycles in opam, but we consider that its ok if one of the edges is tagged with-test, as it can be broken by installing main deps first and then test deps.  However, the tools cannot parse this correctly and so depext fails. This is fixed in opam 2.1 but is a problem in 2.0.  Is more visible recently as such a cycle has been added to dune with csexp and ppx_expect.  Also a similar issue in irmin.
 - some people have suggested using post dependencies to get over this. this sort of works, but all tools have to support this -- for example, ocaml-ci.
  - these post dependencies havent hit opam-repository yet - if there is a way to solve this without them then that would be good.
  - option 1: recommend opam 2.1 everywhere.  should there be a policy around post dependencies.

@altgr: not sure that post dependencies are a good fit in this case, as post-test deps might only get installed after your tests get run. So this really doesnt work for the test usecase. The real solution would be that opam separates the build and test steps.  A bit weird to have the test step after the build step, but thats ok.

A workaround is to use a custom variable as a filter for the dependencies.  By default these tests would never get tried and then manually set the flag when they need to run.  Problematic packages could use a custom variable.

ocaml-ci could do a different scheme: solve for both with and without test and generate dockerfile. @altgr wont work as the revdeps will be removed when reinstall -t is run.


recommendation:
 - create a separate test package for now.
 - or add a flag for now as a custom flag
 - @rjbou: https://github.com/ocaml/opam/issues/4099 


## opam clean
- posibly a bug that build directories arent removed
- sources can be removed if packages not pinned
- crunch

## Future meeting plans

Need to plan out future opam dev meetings, and ensure we invite new projects regularly.

Initial invitees (followed by discuss post)
- fabrice - opam-bin - @altgr to do so
- coq - invite  (emilio?). persons who manage the coq-opam-repository, who is in charge of the CI. @rjbou 
- opam2nix - @avsm 
- docs.ocaml.org - perhaps defer this to the odoc-dev meeting? @avsm to discuss with @jonludlam
- bug hunting  - need a morning reserved for a bug sweep
- windows - after opam 2.1 rc is out