# Agenda

- Issues/PRs bumped to "next beta" which might be bumped to 2.2
  + https://github.com/ocaml/opam/issues/4344 - appears to be entirely a feature, no bugs?
  + https://github.com/ocaml/opam/issues/4489 - is this purely a documentation change?
  + https://github.com/ocaml/opam/issues/4381 (and https://github.com/ocaml/opam/pull/4435) - leave unfixed for 2.1?
- Minor shopping list of checks:
  + Graceful opam update for system compilers
  + Graceful opam update for OCaml point releases (do we have a UI for this?!)
  + https://github.com/ocaml/opam/issues/4188
  + https://github.com/ocaml/opam/issues/4172
  + https://github.com/ocaml/opam/issues/4311
  + https://github.com/ocaml/opam/issues/4305 - bump to 2.2?
  + https://github.com/ocaml/opam/issues/4313 - remove from milestones?
  + https://github.com/ocaml/opam/issues/4201 - bump to 2.2?
  + https://github.com/ocaml/opam/issues/4245 - bump to 2.2?
  + https://github.com/ocaml/opam/issues/4333
  + https://github.com/ocaml/opam/issues/4400 - looks potentially fixable
  + https://github.com/ocaml/opam/issues/4389
  + https://github.com/ocaml/opam/issues/4454
  + https://github.com/ocaml/opam/issues/4455 - bump to 2.2?
  + https://github.com/ocaml/opam/issues/4485
  + https://github.com/ocaml/opam/issues/4490
  + https://github.com/ocaml/opam/issues/4297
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

# Notes

Present: @AltGr, @dra27, @kit-ty-kate, @emillon

## beta4 -> rc

@AltGr: various things moving around with the conflict messages which are nearly there.

- #4344 - @AltGr reckons this is closable.
- #4489 - docs update; can be pushed to 2.2 if necessary
- #4381 - @AltGr - almost certain a 1.2.2 upgrade hangover (initialise the defaults) so could be reclassified as a bug - you should just end up with empty selections. @dra27 will update the issue.
- System compiler upgrading - this should be working; there should be a workflow for it to test it @dra27 will open and issue
- Setting up switches for "OCaml 4.12" or "OCaml 4.11" with automatic upgrade to point releases. @AltGr - default at the moment will not do this. It's not obvious what the change would look like - let's add this to the considerations for opam 2.2.
- #4188 - @rjbou to check and update; @AltGr - this may well have been fixed already (the problem was the code to infer the new switch invariant triggering in a read-only context)
- #4172 - issue is still present; performance improvement **bump to 2.1.1** @emillon - may be able to improve the performance of this by changing opam show slightly. For example, local switches are often unnecessarily scanned. 
- #4311 - slowdown appears to be caused by the switch invariants (@AltGr so it's slower "by design"!). @dra27 - can something be done either with two solves; one to get and fix the invariant and then with that list of packages in the base and then a second solve. @AltGr - for `--installable` the external solver isn't involved; this is actually Dose's SAT solver. @kit-ty-kate - the switch invariant in these cases is `ocaml-base-compiler` (it's come via an upgrade). @kit-ty-kate - `--co-installable-with ocaml-base-compiler.4.11.1` speeds things up considerably. @AltGr - the universe is encoded differently which affects this, too (although it's not clear why that would be responsible for this slow down). @dra27 - does this slowdown still occur even when the switch invariant is _exactly_ the list of base packages from the 2.0 switch? @kit-ty-kate - nope! @AltGr - it sounds as though `--co-installable-with` is usually what the user wants. @dra27 - in fact, given that `--no-switch` was needed in 2.0, would it be better for `--installable` in 2.1 to be assuming the base packages.
- #4305 - @dra27 will update issue - definitely to be fixed; but not 2.1
- #4313 - @AltGr will look into it - the two sequences of commands should be equivalent.
- #4201 - remove from the 2.1 milestone
- #4245 - remove from the 2.1 milestone
- #4333 - link to the new issue @kit-ty-kate added
- #4400 - @AltGr testing
- #4389 - not critical for 2.1
- #4454 - @rjbou to determine
- #4455 - not critical for 2.1
- #4485 - remove from the 2.1 milestone
- #4490 - remove from the 2.1 milestone
- #4297 - @rjbou to determine