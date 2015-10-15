# OPAM multi-architecture switches (cross-compilation support)

A proposal for *per-switch* multi-architecture support in OPAM. In this proposal multi-architecture builds are handled in a single package universe, that is in a single opam switch. We roughly describe how such a system is supposed to work for packages (which information they get) and what installation means in such an universe.

Discussions [here](https://github.com/ocaml/opam/issues/1536) and [here](http://lists.ocaml.org/pipermail/opam-devel/2015-October/001241.html).

## Architecture identifiers

Architectures are identified using the same system as [Debian][1] whose
format is:
```
`$(cpu)-$(sys-abi)-$(c-abi)`
```
In this document we use the variable `$(ARCH)` to stand for these
identifiers.

[1]: https://wiki.debian.org/Multiarch/Tuples

## OPAM switch state changes

An `opam` switch needs to become aware of the existence of multiple
architectures. The following variables are added to the switch
configuration:
```
host-archs: [ $(ARCH1) $(ARCH2) $(ARCH3) ... ]
build-arch: $(ARCH2)
```
The variable `host-archs` holds the list of architecture identifiers
supported by the switch. `build-arch` is a distinguished member of
`host-archs` that represents the architecture of the build machine on 
which opam runs; it is determined automatically by `opam` and is always 
present in a switch. If a single architecture is supported by a switch 
both `host-archs` and `build-arch` are equal.

For each of the value `$(ARCH)` in `host-archs` an installation prefix
`$opam/$SWITCH/$(ARCH)/` is created and populated with the standard
directories `bin`, `lib`, etc. Binary objects, archives, libraries,
executables, etc. in these directories are all compiled for the
`$(ARCH)` architecture. In particular programs in `bin` may not
be executable on `build-arch`.

A new standard directory `$opam/$SWITCH/$(ARCH)/xbin` is introduced
for binaries that pertain to the architecture `$(ARCH)` but do
*execute* on the architecture `build-arch`. An OCaml cross-compiler
for `$(ARCH)` would typically be installed in this directory while
it's non cross version, running on `$(ARCH)`, would be in
`$(ARCH)/bin`.

### Note on file hierarchies

It seems that OS package managers like Debian standardized on
installing things in `{bin,lib,...}/$(ARCH)/` directories rather than
in their own architecture-specific tree `$(ARCH)/{bin,lib,...}/`.

This proposal chooses the latter since it is readily compatible with
the [`DESTDIR`][2] convention and makes it generally simpler to lookup
architecture specific artifacts as a whole by manipulating a single
prefix rather than one for each of the standard directories.

It is however unclear whether deviating from the OS package manager
practice is a good idea or not (I also don't really understand the
rationale behind their choice. They could have installed things under
`/$(ARCH)` and then symlink the filesystem hierarchy standard to the
subdirs of the actual machine architecture).

[2]: https://www.gnu.org/prep/standards/html_node/DESTDIR.html 

## OPAM switch command changes

The `opam switch` command must be given a new `arch` subcommand to
manage architectures.

* `opam switch arch list`, lists the architectures.
* `opam switch arch add $(ARCH)` add the architecture `$(ARCH)` to the switch
   by creating its install prefix and installing in it for `$(ARCH)` all the packages
   currently installed in the switch. If the install fails so does the `add`.
* `opam switch arch remove $(ARCH)` uninstall all installed package of
   `$(ARCH)` and erases the `$(ARCH)` prefix. Trying to remove
   `build-arch` should result in an error.

A new `--archs` option taking a list of architecture identifiers is
also added to the `opam switch install` command. The `opam switch
install` command is in charge of determining the value of `build-arch`
and adding it to the list `host-archs`.

## Package configuration and install

Installing a package in a multi-architecture switch installs it for
each of the architectures and with *the same version*. The package will 
only successfully install if the install succeeds in each of
the architectures mentioned in `host-archs`. See next section for further discussion about the
semantics of installability and install.

From a configuration and install process point of view it means that
the `opam` file of a package to install will be interpreted and
executed once for each of the architecture in `host-archs` in a build 
environment that targets the architecture prefix `$opam/$SWITCH/$(ARCH)` 
and allows to consult the build architecture prefix `$opam/$SWITCH/$build-arch` through
various opam and environment variables. An install always first start by installing
the `build-arch` package and then proceeds to install the other architectures in `host-archs` in no particular order.

A lot of the variables currently mentioned in `opam config list` must now be
prefixed by either `host-` or `build-` to be able to refer to the
properties of the host architecture `$(ARCH)` or those of the build machine 
architecture `build-arch`. For example the `os` variable should be turned into:

1. `host-os`, value of the `$(sys-abi)` component of the current `$(ARCH)`
architecture identifier.
2. `build-os`, value of the `$(sys-abi)` component of the
`$build-arch` identifier.

Of course this extends to the `prefix` variable and all the directory
variables `bin`, `lib`, etc. For example

1. `host-bin` should be `$opam/$SWITCH/$(ARCH)/bin`
2. `build-bin` should be `$opam/$SWITCH/$build-arch/bin`

For compatibility reasons the existing unprefixed variable should be
kept and equated with `host-` prefixed variables (an alternative would
be to introduce only new `build-` prefix variables and assume that 
all the other are implicitly `host-`). 

The build and install instructions should be performed in an environment
that have the following variables: 
```
   PATH=$opam/$SWITCH/$(ARCH)/xbin:$opam/$SWITCH/$build-arch/xbin:$opam/$SWITCH/$build-arch/bin:$PATH
   MANPATH=$opam/$SWITCH/$(ARCH)/man:$MANPATH
   OPAM_HOST_ARCH=$(ARCH)
   OPAM_BUILD_ARCH=$build-arch
```

## Install and dependency semantics

As mentioned in the last section, the install of a package succeeds
if it does on each architecture in `host-archs`. One problem that
immediately arise is if a package has different dependencies on
different architectures.

A naïve solution to the problem is to require that the union of all
the dependencies on each architecture of the package should be
installed and with the same versions --- you may end up installing too
much, but in practice it shouldn't be too bad and keeps the notion of
"this package is installed in this switch" simple.

So we first try to find the direct set of dependencies of the package
on each each architecture mentioned in `host-archs`; we union them and
check that the set is consistent, if it's not the package can't be
installed. If it is we request an install plan for this set on each of the
architectures union them and check that the results are consistent, we
continue this process recursively until we reach a fixed point. If we get 
to it then the package is *installable* and we can proceed to install for
each of `host-archs`. If all the installs succeed, our package is
now *installed*, otherwise it's not.

However this further raises the following problem: a dependency may be
installable only on a single architecture precisely because it is its
very duty to provide support for this architecture *only*. This means
that we need a mechanism to be able to say that this install also
succeeded in the other architectures but as a "noop" install. The
easiest for this would be to add a new field in `opam` saying that a
given package is architecture specific:
```
arch-specific: <list of $(ARCH)>`
```

On a given architecture `$(ARCH)` the semantics is as follows.

1. `$(ARCH)` is not in the `arch-specific:` list. The package itself is deemed
   to be installable if its dependencies can be. At install time its dependencies
   are installed and the instructions of the `opam` file of this package are simply 
   skipped and the install succeeds.
2. `$(ARCH)` is in the `arch-specific:` list. Business as usual,
   checking `available:` included.
   
An example of usage of `arch-specific:` is to package tools for `xbin`
that are specific and only needed for build reasons on a given
architecture.

It is important that `arch-specific:` is not used instead of the
`available:` field. For example if a given package is not supported
under a specific operating system `$OS` this should be specified under
`available:` and the package won't be installable in any
multi-architecture switch that has `$OS` in one of its
architectures. Using `arch-specific:` here would simply end up in a
build failure when the package is used by another and realizes that
nothing was actually installed.

## `.install` file changes

A new `xbin:` section needs to be introduced for the `xbin`
directory.

## Unresolved questions

* An `xbin` like for `libexec` ?
* Package variables `PKG:var`. Should we also have `host-` and `build-` prefix variables ? 
* `depext` interaction
* `opam config env`, should it always point to `build-arch` paths
  or should we have a notion of active architecture ? At least
  the environments we get during build should be consultable using
  `opam config env --arch=$(ARCH)`. 
* Interaction with the
  [configuration variable](https://github.com/ocaml/opam/issues/2247)
  proposal.
* Interaction with `pkg-config`, in e.g. debian the files
  for an arch will be in `/usr/lib/$(ARCH)`. The `pkg-config` we
  get in a build for an `$(ARCH)` in a switch should point to the right
  `pc` files. 


## Alternative designs

An alternative to this is to use one switch per architecture, see for
example [here][3].

However this seems rather inconvenient in practice: switches are a
rather heavy weight construct from an end-user point of view and this
will scale poorly with the number of supported architectures --- which
grows quickly once you start cross-compiling.

There are also a lot practical reasons for which you may need to have
*matching* versions of a package on all the architecture you want to
support, so from an end-user point of view it makes sense to simply
manage those in a single switch, retaining the simple conceptual view
of a switch as a space where you manage a single package universe --- except a
multi-architectural one.

[3]: https://github.com/ocaml/opam/issues/1536#issuecomment-120188494

## References to other multi-architecture systems 

* [Debian multiarch Support](https://wiki.debian.org/Multiarch/Tuples)
* https://wiki.ubuntu.com/MultiarchSpec
* https://wiki.ubuntu.com/MultiarchCross