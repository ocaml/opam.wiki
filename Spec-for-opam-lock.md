This feature aims at easier replication of working development environments for applications (as opposed to libraries).

It is very common in other package managers like `npm`, so we use the same term "lock files" here.

## Status
* Using lock-files is implemented since 2.0
* Generating them has been tested as a plugin in 2.0. Doing it in opam allows finer control and led to small improvements
* The interface and user-experience are really similar in 2.0 and 2.1, unless we decide to no longer need `--locked` to be always specified (see below)
* It seems the feature is still little-known and under-used. Check for ① discoverability concerns, and ② usability issues.

## Usecases
### Get started working on a project

1. Running `opam lock` will create `foo.opam.locked` from `foo.opam`. The file is a copy of the original, but where all dependencies are made strict.

1. That lock-file is expected to be checked-in.

1. Using `opam switch create . --locked` / `opam install . --locked` on a fresh clone will use the lock-file, thus enforce the same versions of all dependencies to be used.

[@avsm q - lockfile might be created on macOS, and then used on Linux]

### CI

On the CI, it's expected to use the lock-file to check against the versions of the dependencies we care about, and for better reproducibility. Just adding `--locked` to the `switch create` command should be enough.

### Out of scope 

#### Work in an installed switch

Dev meeting: for 2.2, out of scope for 2.1. But need to find a user.

## Implementation

### Format for lock files

The opam format already has everything, so locked files are plain opam files.
The cost of this flexibility is that some info gets duplicated between `.opam` and `.opam.locked` files and can get out of sync ; that shouldn't be a problem as long as `.opam.locked` files are generated, and a warning was added when that happens.

### Generation of the files

Running `opam lock` will generate `*.opam.locked` from `*.opam` with the following changes:
- for any dependency, change the version constraint to be strict `{= "current-version"}` ; transitive dependencies can be skipped with `--direct-only`.
- filters are removed (except for `dev`, `with-test`, `with-doc`)
- optional dependencies (depopts or alternatives) are:
  - turned into strict dependencies if installed
  - turned into conflicts if absent
- dependencies that are pinned are stored as `pinned-depends`. Opam will detect the remote of local pins and point to that.

### Changes from 2.1 alpha to beta

* Making `--locked` the default
  this seems obvious for newcomers used to NPM and I agree... In some cases:
  - `opam switch create . [--deps-only]`: here it's clear we probably want it
  - `opam install . [--deps-only]`: less so. You probably only want it if you're in a local switch
  - `opam upgrade`: we probably don't
  - `upgrade`, then `install` again: should we downgrade to the lockfile ?
  - `opam pin .`: ?

  I'd say making it the default for local switches and using `switch create` or `install` seems like a good middle-ground; but we should be extremely careful with moving defaults. And have a `[NOTE]` advertising the auto-lock.

* Consider: having lock-files as overlay to avoid duplication (the locked file would only contain e.g. `depends`, `conflicts`...)

* Concern: portability of lock-files: some packages might be OS-specific, how could we keep that flexibility while still using the lock file ?
  - idea: when locking, analyse where os/arch/etc. variables appeared in the dependency tree or availability ; either drop those, or better, add filters to the resulting locked depends; (but then, what to do when re-running on another setup ? Automatically add a disjunction ?)