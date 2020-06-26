# Agenda
  
- Review last week's blockers
  - depext/cygwin
- Spec Review
  * Lock file spec
  * Depext spec
  * Compiler spec
  * Recursive pinning spec
- Discussion
  * Release scheduling
  * pr backlog

# Notes

Present: @rjbou @avsm @samoht @emillon @dra27.

Depext/cygwin:

- there is a forked opam (on bitbucket?), and a forked opam-repository that exists for Mingw cross compilation.
- also a forked opam-depext plugin which supports using mingw packages from cygwin, which is distinct from the cygwin support
- there is a script which adds a package manager to cygwin, as that doesnt natively provide one (setup.exe is different and for one-off installation sets)
- We could add the cygwin metadata to opam-repository without breaking anything, as that is pure depext rules.
- What do we do if we do not detect the right OS? could we add a test case to make sure packages remain available. @rjbou to investigate.
- Do not solve this for 2.1, but decide when to do an opam release dedicated to nothing but windows support.
- dra27: will investigate and write up a feature spec over next few weeks about this.

Lock files:
- retrieving the vcs hash via duniverse and create opam lock files looks
  possible.  This has the advantage of not requiring a new metadata format
  for duniverse -- just reuse the perfectly fine opam format, which is possible
  thanks to lock file support. @avsm continues to investigate this.
- when pinning have the hash as the version, could possibly use this functionality
  in the future. @rjbou has this code in a branch.
- lots of different workflows for local development. need to figure out which
  ones are used and which ones can be deprecated.  its not complicated, but we
  have too many choices. Its not clear for a new user what all these concepts are
  for.  having a recommended tutorial with some initial workflows would help.
  * Idea: create an "opam tutorial" plugin that does an interactive walkthrough
    for new users -- this could subsume user-setup. avsm needs to look at this
    for real world ocaml, so will start this spec off.

- opam-0install-solver PR: looks self contained but pushed out to 2.2 to get
  more testing. Need to check that this causes no blockers.  2.1 is feature
  locked so nothing new until the existing release branch is cut.

- emillon: opam compiler plugin: can now reinstall a compiler inplace by
  running the build and install commands. As a user need to think about where
  your switch lives and what the compiler is tracking. As a next step, we need
  something to detect if we have a compiler tree where you might want a local
  switch and collect where they want the switches to live. Ready to get some
  testing: will ask Tom Kelly from OCaml multicore team and Vincent Laviron from
  OCaml dev team. 
  - Where to store user data such as switch location? Can edit it during pinning
    ocaml-variants. Can change the OPAMEDITOR variable to do this non
    interactively.

- performance improvements PR. This gives a huge improvement on opam switch
  list-available, especially with a lot of local switches. People who werent
  using opam1 and started opam2 use local switches a lot, and so they end up with
  a lot.  This results in multi-second commands. 

- need a PR to remove the --rec flag to disable this in 2.1. rjbou: is now on the
  project todo for 2.1 on github projects.

- dra27: ocaml version number changing to use debian-style. Where do we want +flambda
  and where should beta2 be.  Need to figure this out in time for ocaml 4.12.
  avsm: also working on ocaml-variants to fix gcc10. Many many patches needed for
  compiler support at this time.

Overall: releases for opam post 2.1 look like they will be "big feature" tickets
for each release. Future dev meetings will discuss specific targets (e.g.
Windows support, and monorepo support, and improved onboarding).  This will let
us release faster and iterate better with more focus.

