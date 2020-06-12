# Report on actions progress from previous meeting

- Last weeks blockers:
  - @AltGr Dockerfile infrastructures for machine migration
- Last weeks actions:
  - @avsm deleted wrong repo label and transferred issues to opam-repository
  - report on spec progress: depext, lock, ocaml compiler, subdir pin
  - @rjbou to investigate ocaml-opam project board
  - @AltGr to transfer camelus to ocaml-opam

- Agenda:
  - Review specs:
    - depext, lock, ocaml compiler, subdir pin
    - assign next specs

# Notes
​
Attendees: @rjbou @avsm @dra27 @altgr @samoht. Notes taken by @dra27, edited by @avsm

## OCaml platform and other high-level things
- Springing out of the OCaml Release Readiness work, can shortly introduce a `platform` "meta" package in opam-repository soon which "locks" the releases of the tools. 
​
## Last week issues
- @avsm moved non-opam issues to their respective repositories
- Get specs to the wiki, then the issue sweep next (process for producing the specs can be advertised on Discuss _after_ the 2.1 specs are done)
- @rjbou blocked by opam-file-format 2.1 - @dra27 will actually do the PR today!
- @rjbou identified depext problem with brew - some packages specify @version tag in depexts for brew and some don't; can't fix both uses at once. @avsm noting that brew allows multiple versions to be installed, and then symlinks the active one, but it's quite brittle (putting it mildly). @avsm providing a cloud mac for now, but would be better to use actual hardware (just because of expense). Problem looks as though `conf-llvm` is a single package, where each major version should be a separate package (to match how OS distros treat the package).
- @avsm proposal to split opam-repository
  * First repo is the base compilers only
  * Second repo is only depexts => considerable CI runs here (can be expanded to test all the known platforms)
  * Third repo is third-party packages => CI can be reduced here
  * Can use `opam-publish` and `dune-publish` to create pull requests to the correct repo
  * @AltGr concerned that it would break git uses of ocaml/opam-repository - @avsm clarifying that the other three are new repos and all three would be aggregated to ocaml/opam-repository so there would be no visible change to users, except those contributing compilers and plugins.
- @rjbou ran a healthcheck over the repository finding bad checksums and missing archives. @avsm two parts to the fix: temporary failure of the upstream archive. Problem is client-specified mirrors (opam 2.2) - at the moment there's a mismatch as the mirrors are only specified when using the https backend (can be manually added even when using the git remote). Second part of the problem is the permanent failure of upstream - need to rewrite upstream to be the mirror. e.g. ocaml/opam-archives repository. @avsm to create repo. @AltGr noted there are hidden package mirror URLs already active.
- Tangential discussion of flags - `compiler` and `conf` therefore can't be used in the package repo. `plugin` could similarly be moved to another repo - @avsm suggested that this could be useful to require plugins to vendor their dependencies.
- @avsm to produce a spec for the split of the opam-repository
​
## Depext spec

- @samoht noting `--with-test` vs `--depext`; @rjbou/@AltGr seeing the use-case as different; @dra27 pointing out that installing a package without depexts opens the possibility of building the depexts instead. @samoht major point that the naming of a new command-line option is is important, as it must be supported for longer.
- @avsm aim should be to remove the plugin completely (so adding an `opam depext` command directly which maintains the CLI of the old plugin but using entirely built-in features)
- Pulling downstream @fdopen patches for depext into the main repo. @dra27 to check that this doesn't conflict with opam when used in Cygwin itself.
​
## Lock spec
- @avsm noting that lockfiles can break depending on the architecture on which the lockfile is generated
- @samoht suggesting that the lockfile could instead be an overlay; @AltGr doesn't expect that to be too hard
- @avsm need to look at being able to partially evaluate formulas so that the lockfile can be the most general locked formula. @rjbou noting that this is essentially a rewrite of the functionality. @AltGr suggesting a halfway solution where the lockfile can be incrementally extended (although more complicated).
- Conclusion is that the current implementation "lock the current switch" is probably not what users expect
- Another halfway house would be to restrict the variables (e.g. os) and at least warn that the lockfile might not work
- Core principle for the lockfile is that you shouldn't need the solver; @avsm suggesting putting the lock in a new field: the lock is a formula, but which is never passed to the solver.
- learn-ocaml and irmin as sample projects to begin with.
​
## Compiler pinning
- @emillon has produced a draft spec - @avsm working on it this week
​
## Recursive+Subpath pinning / multi-package repo
- @samoht has been working on the spec; various questions in the draft spec.
- Long had the ability to have multiple packages in the same repo - the feature extends the support to make pinning more natural for repos containing multiple packages
- The subpath feature aims to make monorepos easier to work with in opam. Problems identified with repos containing vendored code.
- For @samoht, the recursive usecase is clear (could it even become the default) - the subpath part less so (ocaml/opam#3499 with details of the file handling for subpath pinning)
