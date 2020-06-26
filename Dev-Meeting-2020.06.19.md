# Agenda

- Review last week's blockers
  - (none)
- Spec Review
  * Lock file spec 
  * Depext spec
  * Compiler spec
  * Recursive pinning spec
- Discussion
  * binary packages 
  * pr backlog

# Notes

Present: @rjbou @avsm @altgr @samoht @emillon.


Lock Files:
- isolated switches would solve things. andreypopp brought this up.
- louis: how are isolated switches different?
- avsm: they want to lock the opam-repo metadata as well, since that
  is a source of non determinism.

We can do this at the moment by:
- create a switch with a specific URL to a repo
- then use a lockfile
- could add x-opam-repo
- this can be done via a plugin
- need to use the git repo

- rename platform-blog to opam-blog
  - rjbou information is scattered, e.g. graphics tutorial on ocaml.org is out
    of date and gives incorrect opam information since graphics split.
  - avsm to rename repo and move to ocaml-opam org.

- splitting opam lib to be easier to consume
 - louis: we could simplify this to some extend but not to interpret formula
 - rjbou to review the opam2nix PR as it looks in the right direction.

depext integration:
  - prs open now for 2.1alpha2
  - solver changes required so this needs review.
  - need review from louis, he will do this on 29th June onwards, so alpha2 should be possible after that
  - rjbou: slight blocker: we need to test on different platforms that we do not have CI for.
  - altgr noticed alpine issues too
  - avsm create a meta issue for manual tests?
  - samoht what are the fallbacks. rjbou: in the conf package CI there could be a check. 
  - rjbou: contact the reproducible builds people to generate 
  - avsm: can we get rid of conf files that have bad build rules?

compiler:
 - emillon working on the plugin to bypass compiler compilation
 - packages that embed their build time in their source code, and when they got last built and installed.
 - it didnt do what emillon expected as there is some caching. It doesnt use the source tree but there is a copy.
 - (this is using --in-place-build)
 - will be most useful when working on the build tree
 - no need for in place rebuild for remote branches
 - assume-built has changed recently - master branch currently broken but using either 2.0 or 2.1alpha2 should work.
 - need to be careful to replace dependencies first before using assume-built. But this is ok for the compiler plugin since.
  - emillon: knows the build instructions for ocaml, so can run those in ocaml source tree, then do assume-built to get this into the opam world, and then opam will 

recursive pins:
 - need to figure out how to make this usecase work
 - works for companies with monorepos with unrelated packages but not so well with interlocked packages.
 - decision: push out post opam 2.1.  Still too early in the design phase.

