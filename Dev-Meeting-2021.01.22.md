# Agenda

- opam 2.0.8
  + 4.12 status (check with beta1)
  + Any other blockers?
- New issues
  + `opam config var` - https://github.com/ocaml/opam/issues/4503
    - @dra27 proposes fixing tools (either to use `opam var` or set `OPAMCLI`)
    - Because of `opam config var` in editor configurations, restore that specific command
  + https://github.com/ocaml/opam/issues/4505 - recursive treatment of `--locked`
  + https://github.com/ocaml/opam/issues/4507 - user surprise at `opam install .` vs `opam reinstall .`
- opam 2.1 rc (check-list)
  + opam-file-format ready
    + https://github.com/ocaml/opam-file-format/pull/32
    + https://github.com/ocaml/opam-file-format/issues/25
    + https://github.com/ocaml/opam/issues/4394
  + ocaml-mccs ready
    + https://github.com/AltGr/ocaml-mccs/pull/26
    + https://github.com/AltGr/ocaml-mccs/pull/30
    + https://github.com/AltGr/ocaml-mccs/pull/28
    + https://github.com/AltGr/ocaml-mccs/issues/31
    + Have we previously discussed moving ocaml-mccs to ocaml-opam org?
  + opam-publish / dune-release / camelus using opam 2.1
  + cold compiler and src_exts up-to-date
  + Documentation up-to-date
  + Regenerate graph of users, verify that opam 1.2.2 is fully EOL (@AltGr - already done?)
  + User thumbs up on beta for features - not sure of the list at the moment (I think it may now be empty?)
  + opam-lib users happy: opam-publish, dune-release, opam-depext (plugin), camelus, **OTHERS**?
  + opam tools users happy: merlin, ocp-browser, tuareg, mirage, opam-user-setup, **OTHERS**?

# Notes
# opam 2.0.8
- Tests all working - backport PR is ready to merge
- Should be working with OCaml 4.12~beta1 - @rjbou to check before release

# New issues
- #4505 - @rjbou to determine whether to fix for 2.1
- #4507 - @rjbou problem would be calling the solver each time to check the dependencies, so the call would be much slower. @AltGr - another possibility would only to check the direct dependencies with the new flag. @dra27 - a third possibility would be to note the predicate values and see that they've changed and so interpret that as a reinstall. This is related to package parameters and so might be "fixed in passing". @dra27 to update issue
- #4503 - restore `opam config var` for the RC; but ensure PRs open to use `opam var` for the identified tools

# opam 2.1 rc checks

## opam-file-format
- @dra27 to have a look at #4394 (ensuring that `opam-version: "2.1"` and greater is the first non-whitespace/comment line)
- @rjbou will ensure ocaml/opam-file-format#32 is merged for 2.1.3
- ocaml/opam-file-format#25 is non-critical

## mccs
- AltGr/ocaml-mccs#31 may be fixed by a newer GLPK
- Should check that GLPK 5.0 works, since Debian will package it at some point

## src_ext
- Dose 6 is nearly released - @AltGr
- ocaml/opam#4470 adds required support for ocamlgraph 2.0

## opam-lib users
- opam-publish is updated
- dune-release - @kit-ty-kate has a branch (https://github.com/kit-ty-kate/dune-release/tree/opam-2.1) but not yet a PR which has been being tested
- Camelus - doesn't appear to be updated (@ThomasBlanc is away for a while) - but this is perhaps less critical. @AltGr to have a quick look and check the status? 

## CI using opam 2.1

- ocaml-ci is using 2.0.7 - but it's based on docker-base-images which does have a 2.1 binary in it. Kate will test.
- opam-repo-ci is using 2.1 with no problems
- ocaml-ci-scripts - @dra27 will do a PR to set `OPAMCLI=2.0`
- setup-ocaml - @dra27 will check it's uses

## opam-repository-mingw
- @dra27 + @MisterDA will look into that

## opam upgrade
@emillon - it's presently difficult for both developers to test out the betas. We should have some more visible documentation on the process and potentially a tool to help. @AltGr - the install.sh script is supposed to do backups and other things. @AltGr - see "Try it!" at end of https://opam.ocaml.org/blog/opam-2-1-0-alpha/ @rjbou - there is also https://github.com/ocaml/opam/wiki/How-to-test-an-opam-feature (but it's a bit hidden away).

@dra27 - the wiki suggests having an alias for the new binary, but perhaps it would be better to have one for the old binary. So you have a backup of the old opam root and also a way to get back to the old root if necessary.

@emillon - what about local switches, as they're outside the root. @AltGr - the local switches are listed in the root (and this survives the upgrade). @emillon - what about if the local switch is used with 2.1, can it then be used with 2.0? @AltGr - almost certainly not, because the format may be upgraded.

@dra27 - rather than backing up local switches, perhaps we should just warn that that change is one way, so you might have to remake the local switch if you go back

@emillon - yes, the main point is to be clear exactly what backing up means and we do and don't get.