**Next meeting: 17/02/2025 14:00 CET**

*Agenda*:
* look at new issues/PRs in:
  * opam
  * opam-file-format
  * github.com/ocaml-opam/*
* discuss plans for a public meeting
* discuss how to handle the `next`/`3.0` branch
* triage old issues/PRs in the above listed repositories

## 2025-02-17

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6381 and PRs up to #6387 didn't require further discussions

*TOWRITE*

## 2025-02-10

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6379 and PRs up to #6377 didn't require further discussions

*TOWRITE*

## 2025-02-03

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Ryan ([@RyanGibb](https://github.com/RyanGibb))

### New issues/PRs

The issues up to #6374 and PRs up to #6377 didn't require further discussions

### Discussions - Nix depext support

Related PR: [#5982](https://github.com/ocaml/opam/pull/5982/)

The current implementation generates a Nix derivation at each install of a
depext that contains all needed depexts by the switch: new ones (opam packages
to install) and old ones (already installed opam packages). This leads to a
rework of the API for handling the current switch state. A proposal for discussion
was done to keep persistent the Nix derivation file in the switch hierarchy and
only update it when a new package is added; but it needs a removal mechanism to
remove already stored Nix packages from that internal install (there is no
simple way to update that internal install, it would be an update of the file).
It is a very delicate issue to remove depexts in other distribution (user
managed system), but for internal ones (Nix, Cygwin) is doable but have its pro
and cons: some think it is preferable as the user has no way to interact with
the internal install, some think that it is as delicate a non internal install
as user may change it. It is
possible to add this functionality at `opam remove` as it is done now at `opam
install` for system packages install. After some discussions and projections,
we end up by keeping the way it is done currently in the PR (propagate the
information of all needed depext at current state), it may be reused by other
futur depext support, and it won't add the removal complexity (handling
multiswitch system dependencies removal with its own command).

Another review of the PR will be done with that in mind.

## 2025-01-27

No meeting

## 2025-01-20

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6366 and PRs up to #6367 didn't require further discussions

### Discussions

* Alpha release of ocaml-patch soon, to integrate to opam for 2.4 if released for opam 2.4 release process
* Some exploratory work for reftest splitting, not so trivial for dune
* On `opam admin` split, we'll try to keep git history, and need to manage how to move issues (different orgs) & PRs (reopen?)

## 2025-01-13

No meeting

## 2025-01-07

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))

### New issues/PRs

The issues up to #6357 and PRs up to #6343 didn't require further discussions
