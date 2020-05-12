This feature  aims to integrate the external opam-depext plugin directly into the opam client. This will have the following benefits:

- External dependency installation works directly via `opam install` rather than requiring an additional `opam depext` subcommand which does not implement the full set of `opam install` options.

- User installations will be faster as the solver no longer needs to be invoked twice (once by depext and once by opam itself)

- Better user feedback in the event of an error involving a missing external system dependency.

## Status

- Committed for inclusion in opam 2.1.0
- Refining the defaults for opam 2.1.0~beta, so the implementation is still subject to change.

## Usecases

All of the current usecases of the opam depext plugin need to be supported. 

### Continuous Integration

For CI, opam depext is usually used as follows:

```
export OPAMYES=1
opam pin add -n <pkgs>
opam depext <pkgs>
opam install <pkgs> --deps-only
opam exec -- <build>
```

This sets up the environment such that the local build can be done with a working OCaml and dependency set.

In the case of caching CI systems, there is a slightly more elaborate step:

```
export OPAMYES=1
# copy *.opam to local build dir
opam pin add -n <pkgs>
opam depext <pkgs>
opam install <pkgs> --deps-only
# copy remaining source tree to local build dir
opam exec -- <build>
```

This helps preserve caching in the CI so that most of the opam commands are only run if the *.opam metadata changes.  An example of a CI that does this is https://github.com/ocurrent/ocaml-ci (which generates Dockerfiles).

The OPAMYES globally ensures that CI jobs do not go interactive.  It is also customary to set the `CI` variable to a non-empty value to indicate that the job is running in a batch scheduler somewhere.

### User Installation

Currently many pieces of documentation recommend the following workflow for installing an opam package:

```
opam update -u
opam depext -i <package>
```

This is an interactive process; the user is currently prompted to optionally install both the opam-depext plugin, and also from the underlying package manager.

There is also a hybrid use case, to simply record the dependencies needed:

```
opam depext -l <pkgs>
```

The result of this can be recorded for later use in a build or package system.

## Design Considerations

### Security

There is currently a clean separation between `opam depext` (which can elevate opam to administrator privileges using `sudo` or `doas`) and `opam install` (which runs only with user privileges, and a sandbox for third party code).

This feature combines them both, and so we need to clearly communicate when administrator privileges will be invoked by an `opam install`.

Using `sudo` on shared infrastructure such as a university machine will also fail badly. Therefore, the defaults need to be clear that administrator privilege is not required by default.

### Performance

Previously, the user could control when the system package manager would be invoked. In some cases (such as Homebrew), this can be quite a slow process.  In the case of CI systems, having an ordered set of commands instead of just one helps with caching build results.

Therefore, it is important to have some specific control over when the depext functionality is invoked.

## Implementation

* TODO <describe the current implementation here>