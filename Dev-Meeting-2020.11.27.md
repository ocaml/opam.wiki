# Agenda

- opam 2.1 beta4
- Other things
  * `hidden-version` issue with OCaml 4.12 and actions for 2.1

# Notes

## opam 2.1 beta4

opam-file-format 2.1.2 with the various fixes.

## hidden-version

- Rename `hidden-version` to `avoid-version` (opam-repository to use both just for the existing packages)
- Post-process solutions to see if packages have changed to be hidden and warn (with a default of not installing)
- ocaml.4.12.0 needs to be tagged `hidden-version`h 

## https://github.com/ocaml/opam/issues/4452

@AltGr maybe earlier in opam 2.0 it might have been better to have an explicit flag to build without a solver might have been better, but seems too risky to change it now.

@Kate - related, but the "From Sources" info on https://opam.ocaml.org/doc/Install.html includes links to opam 1.2.2 and 2.0.2! @dra27 - oops, let's update that just to refer to the "full" tarball and link to the releases on GitHub.

## Travis

We need to move the jobs from Travis to GitHub Actions during December (@rjbou may have a look next week).