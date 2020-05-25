## Better management of multi-packages repositories

It has always been been very common to define multiple opam packages
into the same Git repository. With `dune`, this is becoming the norm:
`dune` does not distinguish between internal packages (those defined
inside the same repository) and external ones. It is now very common
to move packages around, to consolidate a collection of repositories
into a big mono-repo, to vendor depdencies, etc.

`opam` has always partially supported that workflow: you could add
`p1.opam` and `p2.opam` at the root of the repository to defines the
packages `p1` and `p2`. However, most of the `opam` command only
see top-level opam packages which make it difficult to compose
repositories transparently.

The 2.1 release of `opam` ensure that each opam sub-command can
consider all the opam packages present in a repository, even they are
not present at the top-level.

rjbou > Note that it is a pinning feature before to be an install feature. The
install features come directly from the already present automatic pinning on
some cases.

### Install All

To install all the packages of the current repository:

```
$ opam install . --recursive
```

- Issue: opam WARNING doesn't tell which file it comes from

  > rjbou > which warning ? If it is the linting warning, it is the same
  behavior than normal pinning, i.e. the warning/error lint refers to the
  package that is displayed on the line above

- Issue: for vendored code, this will not work as expected: in most
  of the case it will try to install too much packages (as vendored
  code can be an over-approximation of the dependencies). In practice
  some dependencies can have broken opam files (.e.g the test of
  dune-configurator). We should use the same mechanism as `dune` to
  tag vendored dependencies.
  > AltGr > "does not work as expected", could you elaborate on what you would expect ? I find it difficult to make sense of pinning a package with vendored dependencies. Maybe they are git clones and you want to make them separate pins ? Or should they be ignored ?

  > rjbou > On other discussion, pinning/installing vendored code is wanted.
  Ftm, there is no distinction between vendored code and normal code
  subdirectory

- Issue: `opam` is scanning `_build` so it will get duplicated opam files
  > rjbou > Need a fix

- Issue: how to ignore a sub-directory? (e.g. `_build`) ?
  > rjbou > related to #4195, need to ignore `_build` directories

- Issue: apparently there is some pinning going on, but there is no way
  to set the options (and there might be some cryptic messages related
  to `--working-dir`)
  > AltGr > Could you elaborate on the specific messages that you found cryptic ?

  > rjbou > It is here the same behavior than `opam install .`, there is some
  pinning done, but if you want to give pinning option, it is better to use pin
  command

### Install one / a subset

To install a subset of packages:

```
$ opam install <path1> .. <pathn>
$ opam install --subpath=<path1> --recursive ? # ???
```

- Question: what's the difference between `opam install <path>` and `opam
  install --subpath=<path> ?`

  > rjbou > `opam install <path>` package have its url set to `path` while with
  `--subpath` the url is `.` and `path` as a subpath . This subpath note is
  needed to know to which root belong the package, and then permit the
  rec/subpath actions (unpin, remove, install, etc.)

- Issue: `--subpath` cannot be repeated

  > rjbou > Need normalisation with `opam install` multiple dirs handling

### Install all dependencies

To install the dependencies of all the packages in the current
repository:

```
$ opam install <path> --recursive --deps

```

### Pin All

```
$ opam pin add <url> --recursive
```

- Issue: how do you set the version

  > rjbou > as with pinning several opam packages at root, it is not possible
  to set version via cli

### Pin one / a subset

```
$ opam pin add <name>.<version> <url> --subpath=<path>
```

### Publishing

Question: do we need to add a new file in the opam file to select the subdir?

# Example Projects

## Tezos

Tezos has opam files in subdirectories, since they have ~50 opam packages and so they cannot sit in the root.  See [opam-repository issue](https://github.com/ocaml/opam-repository/pull/16215#pullrequestreview-395396703)

There is also a testcase on [opam-rt](https://github.com/ocaml/opam-rt/blob/master/src/tests/pin_advanced.ml#L179)
