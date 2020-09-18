Present: @AltGr, @emillon, @avsm

# Notes

- compiler plugin
  - @NathanReb to help out, and the first version has been announced on discuss and sent to opam-repo!
  - initial version which does switch creation, and more features to follow
  - works with 2.0 and 2.1 opam as it only shells out and not call opam-lib

- 2.1 beta status
  - 2 severe bugs in beta1. first check for sandboxing was broken so it breaks opam init. Scripts werent initialised in order and so scripts would disable sandboxing.  Now fixed in beta2, so delaying more public announcement until then.
  - @avsm is working on ocaml.org refresh and so will report on opam.ocaml.org merging soon
  - Solver invariant failures were too verbose and that is now fixed in beta2 as well.

- test deps and opam depext
  - opam depext -yt installs the root package and test dependencies which is causing packages to fail
  - this is currently causing failures in Irmin and other projects.
  - looks like a quick fix in opam-depext is quite invasive, so this will have to be a 2.1-only fix for CI
  - @avsm notes that the CI containers do include opam2.1 snapshot binaries as well
  - would be useful to add opam 2.1 installation option to the github actions for ocaml

- Platform plan:
  - as per OCaml Workshop keynote, @avsm is arranging to put the slides online at ocaml.org
  - taking a bit longer as infrastructure needs a refresh
  - creating a library to represent incubation status of tools
  - proposes to make the last opam meeting of every month a wider Platform meeting, with lead maintainers attending and an update of the broader picture. Minutes from this meeting can form the "Platform monthlies" on discuss.