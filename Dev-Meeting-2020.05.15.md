# 15th May Dev Meeting

## Agenda

- Report on actions progress from previous meeting
  * @avsm: creation of ocaml-opam org to move repos into
  * @avsm: creation of draft specs for opam 2.1
  * @rjbou: to check for missing issues on todo list
    * `best-effort` ui: display ignored packages
    * add a way to add lint via api (for camelus/opam-publsh, issue already opened on the latter)
  * @avsm dev reports
- Decision
 - labels for the project (https://github.com/ocaml/opam/labels).
- Discuss: security implications of https://github.com/ocaml/opam/pull/4166
  * fixed in https://github.com/ocaml/opam/pull/4197
- Decision: when to schedule issue cleanup and activate bot

Feature Dive:
- opam-depext spec: https://github.com/ocaml/opam/wiki/Spec:-opam-depext-integration

Find owners for these specs:
- opam-lock: opam team (#3734)
- subdir pins: @hnrgrgr/tezos team
- switch invariants: @dra27/@altgr (part of windows too)
- better switch creation for local compilers: comes with switch invariant, related to #3713 @lpw25, #3708 @avsm, and #3932 @vogler

# Meeting Notes

Attendees: @rjbou @avsm @dra27 @altgr @samoht. Notes taken by @dra27, edited by @avsm

## @avsm creating a new GitHub org.

- ocaml-opam organisation created to house opam-rt, etc. ocaml/opam and ocaml/opam-file-format staying where they are - just the dependencies. 
- Other projects doing similar - the idea is to allow admins to be created for individual OCaml projects as they get bigger, which can never be done for ocaml/ocaml
- @avsm noting that GitHub redirects only once, so if the repos move again then links will break

## Actions update

- @avsm depext spec took some time; need to assign owners to specs.
- @rjbou TODO list issues. Personal TODO list item is improved API to allow Camelus and opam-publish to add new lint items.
- @avsm Experiment with organisation-wide project board on ocaml-opam; actioned to @rjbou
- @AltGr - working on the Docker containers; nearly ready to hand to @avsm.
- Release readiness team for Platform tools is forming upstream in OCaml dev team for the 4.11 release and onwards. For opam, specifically want to avoid the execvpe debacle from 4.05/4.06
- 2.1 release - no problem if the release takes several months to be released, but it's critical that we bring our issue backlog and design process back up to speed as it has become overwhelmed by the number of requests.

## Issue and spec sweep

- @avsm moving the 4 `STATE: WRONG REPOSITORY` issues and then deleting the label
- we deleted a number of unused labels live in the meeting, which were either unused or of no historical import
- @avsm proposes pausing development to deal with the specifications and backlog of issues. Consensus from team that this would be useful. Focus is on the wiki specifications first.

## Security issues
- @samoht suggested private project for security issues.
- @avsm On specific issue with /tmp erasing. Additional guards should be in place for deleting directories which are outside the opam root.
- @AltGr its unlikely to affect older opam releases due to how the call was used, but @rjbou has fix for 2.1+

## depext spec
- @avsm - couldn't find documentation for how to turn depext off. Missing documentation for how the entire feature works, rather than specifically how the CLI works.
- @AltGr cool demo of depext in action to dev team.
- @avsm noted the four-levels of subcommand to configure depext support which needs simplifying (@rjbou done - there's now `opam option`).
- @samoht note that deprecation and removal need to be in separate releases!  Doing both in one go is a recipe for user confusion.
- Next steps for the spec: @rjbou to own the spec and continue it (@dra27 side-note that `opam install conf-mysql; opam install mysql` should not attempt to install `conf-mariadb` because there's an available depext _which is installed_ already)

## lock spec
- @AltGr to own and start work on it - use-cases initially.

## Support for local compiler testing
- @gasche had a script for OPAM 1.2.2 which allowed compiler development - never worked in 2.0
- @rjbou - draft blog post from the past on developer use-cases
- @avsm to take this one over and post a spec.

## Minimum version support

- @dra27 noted that packages in opam-repository depending on opam libraries are >= 4.03; Debian's oldest is at 4.05. So moving minimum to 4.03 would be completely painless. @avsm suggests tracking Dune (so 4.08 minimum) - no problem for Debian latest which is at 4.08, would need care with opam-repository to guide other packages through it (odig, etc.).