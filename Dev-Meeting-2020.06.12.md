# Agenda

- Review last week's blockers
  - (none)
- Spec Review
  * Lock file spec 
  * Depext spec
  * Compiler spec
  * Recursive pinning spec
- New specs
  * user-setup moved to ocaml-opam
- Switch invariants
  * add a mechanism to add a version constraint to work with the compiler scheme

# Notes

Present: @dra27 @rjbou @avsm @altgr @samoht @emillon. Notes by @dra27 edited by @avsm

## Specs

### opam-depext

- @rjbou has a fix to deal with the mariadb/mysql issue which causes the solver to prefer the installed packages always
- @avsm remaining issue on removing the plugin? @rjbou keep the plugin for compatibility with scripts only with a post-install message as appropriate to warn that it shouldn't be being installed any more.
- @avsm No further material changes, just bug-fixes.

@avsm - spec committed.

### opam-lock

- Possible use-case for learn-ocaml - @AltGr looking into it further
- @avsm - not clear how to use it for multi-package repositories?
- Needs to warn that the locks should only be made for binaries. @AltGr flags can be used in 2.1 - need to check that 2.0 ignores them. @avsm CI use-case might want to use lockfiles. @avsm What about during rev-deps testing - lockfiles ignored at that point?
- @avsm - so a clear ban on lockfiles in the repository
- @avsm - will using lockfiles mean that bounds in opam files don't get updated. @AltGr CI on opam-repository should catch it - @avsm although this pushes more on to users. @dra27 Perhaps CI for packages themselves should always be testing both with and without lockfiles to ensure the bounds are correct?
- @AltGr - at the moment, the lockfiles aren't used by default. If you're creating a switch just for the application, so should `opam switch create .` use the lockfile by default.
- @avsm - perhaps not the default for now, but in future it could become the default?
- @samoht - more and more packages are starting to put hard constraints in on packages; need to be careful that lockfiles don't encourage this further - it may just be that we need to add options to ignore certain constraints.
- @avsm - for Jane Street 0.14 release, would be useful to be able to specify ignoring of specific constraints. Possible of "unlock" files? @samoht - this leads to not wanting to change the default workflow.
- @avsm - wondering if locked is the wrong terminology (there's `--lock-suffix` which simply defaults to the `.locked`)? @emillon - could also want to use this to test against incompatible different versions (e.g. have a lockfile which builds against core 0.12, 0.13 and 0.14).
- @avsm - missing for the binary use-case is a check/block that a "binary" package didn't install libraries. @AltGr - could add tag or a field. @avsm no problem with a flag as long as 2.0 just ignores it.
- @avsm - for now, the arch/os problem doesn't block as the lock file can be manually updated. @samoht - could consider adding some support for being able to work out how to generate it?

Three use-cases:
1. learn-ocaml
2. irmin-unix 
3. Jane Street core releases (unlock test)

### Compiler

- Plugin can create switches. It wraps `opam update` to follow the branch and updates the compiler. At the moment, the only 2.1 feature is the unsafe reinstallations, so it should be easy for the plugin to work in 2.0 and error only if the required feature is not present.
- Possible future direction to look at using the Dune build, or a hybrid where `make` just builds the things not already built by the compiler's dune files.

### multi-package repos

- Decision - only one version of each package in each repository? It's considerably more complicated if it's permitted to encounter more than one version of a package's opam file.
- Pinning and installing a subset of packages. Need to be able to ensure that if you're installing just one package, but need a way of specifying that all of that packages are pinned as well.
- New field needed if the packages want to be published from a subdirectory. @rjbou - at the moment as implemented the support is only for pinning; intentionally blocked from the repository. @samoht - if there's only version of each package in a repo, then the subpath field isn't needed (because you can scan to find the package).
- @avsm Fundamental problem this is trying to solve is that the opam files don't want to be in the root of the repo (Tezos being the big use-case)
- Can get an example from Jane Street (mono-repo), Cohttp (virtual packages).
- Does dune-project opam file generation solve these use-cases?
- @avsm no matter how well opam solves this, it remains a Dune problem (in order to keep it for 2.0)
- @avsm The feature still feels part-baked - feeling at the moment would be to convert cohttp to use this model and see how it plays out?

@avsm - keep the code, but move the exposing of it to 2.2
@rjbou - the feature at present this is all for pinning, not for package release.

@samoht - however, it's the case once users can pin this way that the request will follow to publish this way too.

@avsm - postpone the feature to 2.2 when the whole thing can be looked as seems better.

@AltGr - could squeeze in the recursive lookup of opam files?

@avsm - risks that then being relied on later!

Conclusion that this will be disabled for 2.1 and then picked up potentially as the headline feature for opam 2.2.

### switch-invariants

@dra27 Is it worth adding a function over parts of the version?! e.g. have a function which says there's "+flambda" in the version?

@AltGr Alternative is to split ocaml-variants properly so that it becomes a virtual package with, e.g. ocaml-variants-flambda, etc.