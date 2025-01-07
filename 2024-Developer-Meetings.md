**Next meeting: 07/01/2025 14:00 CET**

*Agenda*:
* look at new issues/PRs in:
  * opam
  * opam-file-format
  * github.com/ocaml-opam/*
* discuss plans for a public meeting
* discuss how to handle the `next`/`3.0` branch
* triage old issues/PRs in the above listed repositories

## 2024-12-16

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6339 and PRs up to #6335 didn't require further discussions

* [#6335 (comment)](https://github.com/ocaml/opam/pull/6335#issuecomment-2545824501): changes to opam admin check, disable `--with-*` selection

### Old issues/PRs

* [#6114 (comment](https://github.com/ocaml/opam/issues/6114#issuecomment-2546162563): preliminary work for externalising `opam admin` as a plugin

## 2024-12-10

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6329 and PRs up to #6330 didn't require further discussions

* Nix [issue](https://github.com/NixOS/nixpkgs/pull/363770) with sandbox, as they need to mount some directories inside `/run`. A PR will be opened ([#6333](https://github.com/ocaml/opam/issues/6333), but we need a more generic way to do it if the situation happens again.

### Old issues/PRs

* [opam-publish#165 (comment)](https://github.com/ocaml-opam/opam-publish/issues/165#issuecomment-2545416381): Proposal: Integrate Opam CI Lint Functionality into opam-publish
* [#6316](https://github.com/ocaml/opam/issues/6316): opam env for CI
  * we are going for the json output way, and let the CI job work with that information

### Discussion: release 2.4

OCaml 5.4 is planned to be released on april, we can do the opam 2.4 release just before (as planned).

## 2024-12-02

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6322 and PRs up to #6321 didn't require further discussions

* Fail when trying to pin a package whose definition could not be found instead of forcing interactive edition: [#6319 (comment)](https://github.com/ocaml/opam/pull/6319#issuecomment-2523673953)
* [#6321](https://github.com/ocaml/opam/issues/6321): Upgrade to opam-file-format 2.2.0
  * waiting for opam-file-format menhir switch [off#60](https://github.com/ocaml/opam-file-format/pull/60) and [off#58](https://github.com/ocaml/opam-file-format/pull/58)
  * needed for the OCaml 5 support

### Old issues/PRs

We took a look to [2.4 list](https://github.com/ocaml/opam/milestone/62). There is already a lot of PRs, on all states (from rework to last review tbd), we will try to have the maximum merged.

#4933 (repo add/set-url: add --no-action) lead us to a discussion to update `repos-config` file format, to be more simple and more descriptive (see [#4933 comment](https://github.com/ocaml/opam/pull/4933#issuecomment-2523714418) and [#6327](https://github.com/ocaml/opam/ssues/6327).

### Discussion: release 2.4

* Beginning of process on mars 2025 for a final release april
* Kate wants to focus on performance works, patch & tar via libraries

## 2024-11-25

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6310 and PRs up to #6309 didn't require further discussions

Discussion are in the comments of these issues/PRs
* [#6307 (comment)](https://github.com/ocaml/opam/issues/6307#issuecomment-2498025447), Running opam env in non-cygwin bash on windows adds /cygdrive prefixes to each entry of PATH
* [#6308 (comment)](https://github.com/ocaml/opam/issues/6308#issuecomment-2494751528), Add action for publishing package to WinGet
  * Very welcome!
* [#6309 (comment)](https://github.com/ocaml/opam/issues/6309#issuecomment-2498035203), Don't ask confirmation when pinning a new package


### Old issues/PRs

Same here, resulting discussion are in the PRs as comment
* [#6274 (comment)](https://github.com/ocaml/opam/issues/6309#issuecomment-2498035203), Make it so pin list display the current revision of the pinned repo
* [#6217 (comment)](https://github.com/ocaml/opam/issues/6217#discussion_r1858702399), [#6217 (comment)](https://github.com/ocaml/opam/issues/6217#issuecomment-2501050272), Use a C stub to call uname(2) instead of calling the uname(1) command
* [#5563 (comment)](https://github.com/ocaml/opam/issues/5563#issuecomment-2501493991), source: add `--no-checksums` & `--require-checksums` flags
  * Lead to a more global discussion on how these options are handled, cf [#6311](https://github.com/ocaml/opam/issues/6311) & [#6312](https://github.com/ocaml/opam/issues/6312)

### Discussion: What is the best way to start using OCaml 5 features?

* Existing PRs: [#5877](https://github.com/ocaml/opam/issues/5877) & [#6192](https://github.com/ocaml/opam/issues/6192)

We can't switch to OCaml 5 only, some distribution would no more be able to ship opam because of the absence of OCaml 5. To handle that backward compatibility, it is possible to use thread implementation for 4.14, but it is slower ; or detect 4.14 usage and use another library, but it can lead to more complication.
We aim to try to keep it possible to run "single-domain" so that OCaml 4 can be trivially shimmed. If that becomes too hard or, for example, we have a compelling case for effects, then we can revisit and perhaps decided to nominate an LTS release to keep native 32-bit support around for a bit longer.


## 2024-11-18

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6300 and PRs up to #6303 didn't require further discussions

### Looked at the "consider closing" tickets

All consider for close tickets were closed (too old, fixed or no feedbacks) except for [#5762](https://github.com/ocaml/opam/pull/5762) which was deemed relevant in to help users test fixes locally easier/faster.

### Discussion: software heritage fallback fixes (#6036)

Summary in https://github.com/ocaml/opam/pull/6036#issuecomment-2483538866
Once the fallback really used (with all the needed tooling, etc.), it'll be possible to reintroduce some other tools support.

## 2024-11-12

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6291 and PRs up to #6290 didn't require further discussions

### Release 2.3.0

The final release was given a go, no issue declared.

### Discussion: improve the testsuite - follow-up

Following last dev meetin test suite discussion, we continued it with David.
We precised some elements:
* Once a prefix file is added, it can be changed only concerning the addition of new scripts, it can't be updated with an environment update
* Several prefix files can be present (same level or waterfall)
* We'd go for the move of existing test, first with the ones that are a command options exhaustivness (like lint or pin ones)
* Keep in mind windows when doing the newt test engine :)
* We should keep in mind performances, and more specifically the ability to run a specific test

## 2024-10-28

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6269 and PRs up to #6256 didn't require further discussions

### Discussion: improve the testsuite

There is an issue with the testsuite:
* one file by command or subcommand
* if it is not append, environment of test below the addition may change
* if it is append only, we no more have tests of same element in the same area

For example (not real): in an `opam install` test, if we want to add a test in the section in the middle of the test file concerning "--deps-only" by adding a new package in the used repository, it will change the repository to the rest of the test. If we remove the package from the repository after that added test, it still remains on an opam command, the environment may not be exactly the same. 

The proposed solution is to change the testsuite from files to a set of layered files
```
tests/reftests/
  |- pin
    |- prefix.test <- the prefix for all the tests under this directory
    |- scan
      |- targets.test
      |- kinds.test
```
Like that for we still have the test of same element in the same area, and we have the append only part. The prefix is here to avoid duplicating the several setup (scripts, repo, etc.).
One of the cons is that it wil result in thousand of little test files. Not really an issue. The issue will be on the thousands of opam root créated, but it is not too big.
It will also only target test not depending on OCaml opam repositories.
There is also an issue on how to transfer current test suite to the new one:
* keep as is and only add new ones in subdirectories: it goes against the same test near location idea, hard to find where this features is tested
* move them into several tiny tests: we can't ensure that the new test reproduces exactly the same environement before the bug fix (it is possible but too time consuming)


## 2024-10-21

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6248 and PRs up to #6252 didn't require further discussions

### Discussion: improve the release process

*TOWRITE*


## 2024-10-14

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

* [#6232](https://github.com/ocaml/opam/issues/6232) **(install.sh binaries do not work on OpenBSD 7.6)** Kate will have a look during the release of opam 2.3.0\~beta1 later today but the issue seems to be a bit tricky to deal with as previous versions of the API seem to not work at all

The issues up to #6235 and PRs up to #6236 didn't require further discussions

### Discussions

*TOWRITE*


## 2024-10-07

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

* [#6217](https://github.com/ocaml/opam/pull/6217) **(fix getconf call on openbsd)** is a PR to backport to 2.3. Do we want to backport the whole PR or just the fix? Kate thought it might be too annoying so it was agreed to backport the whole thing, but looking post-meeting it wasn't that bad so the question is still up in the air for now.
* [#6219](https://github.com/ocaml/opam/pull/6219) **(fix lint W59 with local paths)** is a fix for a 2.3 regression. The question of whether a url is a local archive or a local directory can't be anwered only from reading the file. It could be interesting in the future to show this explicitly by either using the "unused" (currently aliased) `archive:` field or constructing a pseudo url `archive+file://...`. In the meantime the approximation for local paths was accepted. Raja will update the PR.

The issues up to #6218 and PRs up to #6225 didn't require further discussions

### 2.3 release cycle

* [#6135](https://github.com/ocaml/opam/pull/6135) **(exhaustive tests for opam pin)** *TOWRITE*
* The 2.3 release cycle is one week late compared to the anticipated schedule due to a couple of regressions detected in 2.3.0\~alpha1. We'll release an alpha2 or beta1 on Thursday.
* While working on [#6135](https://github.com/ocaml/opam/pull/6135) Raja saw some issue with `opam pin scan` on windows which outputs spurious `\r`, however those characters are passed directly to `opam pin add` since it's piped to it. David will have a look at it.


## 2024-09-30

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

* *TOWRITE*

The issues up to #6202 and PRs up to #6214 didn't require further discussions

### Old issues/PRs

* [#6124](https://github.com/ocaml/opam/pull/6124): *TOWRITE*

### Discussion

* subject "what to do during alpha/beta/rc phase of a release cycle": *TOWRITE*

## 2024-09-23

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))

### New issues/PRs

- [#6202](https://github.com/ocaml/opam/issues/6202) **(opam exec -- ./script.sh fails)** David has an idea of what could be wrong and will have a look
- We had a quick review of the [blog post for 2.3.0\~alpha1](https://github.com/ocaml/platform-blog/pull/105)

### Old issues/PRs

- [#5809](https://github.com/ocaml/opam/issues/5809) **(local git repositories include untracked files)** David wondered if someone is working on this issue in time for the next 2.3.0 alpha or beta. Kate remembers that Raja had a look at it during ICFP. The issue was assigned to Raja while waiting for next week's meeting.

## 2024-09-16

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6195 and PRs up to #6197 didn't require further discussions

### opam 2.3 release

We agreed on trying-out branching the 2.3 branch for the alpha. The release is planned for Thursday. Before then we'll have a look at:
- [#5564](https://github.com/ocaml/opam/pull/5564) **(Stop populating opam file with extra-files)**
- [#6124](https://github.com/ocaml/opam/pull/6124) **(opam admin compare-versions)**
- [#5960](https://github.com/ocaml/opam/pull/5960) **(opam admin migrate-extrafiles)**
- [#5665](https://github.com/ocaml/opam/pull/5665) **(mark future opam files as unavailable)**
- [#5381](https://github.com/ocaml/opam/pull/5381) **(fix when user belong to more than 32 groups)** The bump to dune lang 2.6 needs to be in the changelog and the dune lower bound need to be updated in the opam files. Raja will review it
- [#6027](https://github.com/ocaml/opam/pull/6027) **(improve rsync error message)** Raja will review it
- [#6188](https://github.com/ocaml/opam/pull/6188) **(opam 2.2 misdiagnosing parse errors for opam-version: "2.2")**

### Discussions

- Weekly meetings can be advertised a little more than they are for people who want to contribute and come ask questions
- Questions about the location of the install script came to us. We think it would be nice to have a install script in opam.ocaml.org/install.sh and in ocaml.org which would redirect to the github script. This would offer an easier way to remember how to install opam.

## 2024-09-10

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))

### New issues/PRs

The issues up to #6194 and PRs up to #6192 didn't require further discussions

### opam 2.3 release

We think the opam 2.3 release cycle could be started next Thursday. This would give us time to have an alpha, beta, rc and final with 2 weeks of testing between each of them, as well as giving everyone time to look at what's left in the 2.3.0\~alpha1 milestone, and still have the final release before November.  
We will decide what to do at the next weekly meeting.

## 2024-09-03

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam-repository compiler packages reorganization

David talked about a way to make the `ocaml-base-compiler` and `ocaml-variants` packages easier to update and patch in opam-repository, in preparation for the patches required to have OCaml >= 4.08 with Windows support.

Currently `ocaml-base-compiler.<version>` and `ocaml-variants.<version>+options` duplicate a good chunk of the package. The goal would be to unify them into a new `ocaml-compiler` package and make `ocaml-base-compiler` and `ocaml-variants` depend on it with the addition of `ocaml-option-vanilla` for the former.

While talking about this, we also talked about the `host-*` and `arch-*` packages that have broken lock files since their merge in opam-repository ([#6042](https://github.com/ocaml/opam/issues/6042)).
A temporary solution would be to make those packages be `os = "win32"` only. This change wouldn't require anyone to recompile their switch and would fix `opam lock` regardless of the opam version used.
A more long term solution (e.g. packages like `eio_main` suffer from this too) would be to have a truely portable lock file by keeping filters in the lock file. Those filters might have to be merged with the `available` field of the package.

We also briefly talked about possible future plans for package variables and cross-compilation.

### New issues/PRs

The issues up to #6185 and PRs up to #6186 didn't require further discussions

### Old issues/PRs and opam 2.3 release

We agreed on starting the release process for 2.3 but first we looked at all the issues and PRs in the 2.3.0\~alpha milestone and tried to finish and merge a handful of them together. 6 were finished, reviewed and merged, but 20 still remained to be looked at.  
A handful of them were also moved to a new 2.4.0\~alpha1 milestone as we do not have time to work on them in a reasonable amount of time in this release cycle.

## 2024-08-19

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Keryan ([@Keryan-dev](https://github.com/Keryan-dev)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6160 and PRs up to #6154 didn't require further discussions

### Releases

opam 2.2.1 was proposed to be released. One backport PR missing is [#6143](https://github.com/ocaml/opam/pull/6143) backporting a still-in-discussion PR to fix the issue Windows 11 have with a broken version of curl shipped by a recent update. We're unsure if the fix is correct and would like David's input before doing anything hasty. In its current state, the `2.2` branch backports regression fixes that users have noticed (see this [Discuss post](https://discuss.ocaml.org/t/how-to-list-all-root-dependencies-in-the-current-switch/15142)) so we think we can release it in its current state and look at a 2.2.2 release if necessary for the Windows 11/curl issue. The release announcement will contain a disclaimer about the current state of opam in Windows 11 to make sure users are aware of it.

Kate released a new version of opam-depext as the previous release was broken. The cause is the lack of CI, however given the deprecated status of the package we will only add a new CI if further work is done or to be reviewed in opam-depext.

### Triage old issues

This week review list:
- [#6106](https://github.com/ocaml/opam/pull/6106) **(fix unhelpful conflict messages)**
- [#6130](https://github.com/ocaml/opam/pull/6130) **(upgrade to opam-0install-cudf)**
- [#5665](https://github.com/ocaml/opam/pull/5665) **(mark unsupported versions of opam unavailable)**
- [#6122](https://github.com/ocaml/opam/pull/6122) **(recursive opam install --check)**
- [#6132](https://github.com/ocaml/opam/pull/6132) **(ensure git submodules are fetched correctly)**

Further context were given on a couple of those PRs:  
- [#6130](https://github.com/ocaml/opam/pull/6130): Kate is hoping to convince a number of users to switch to the `builtin-0install` solver as she believes the solver is ready for a more general day-to-day use outside of CI systems. Her goal would be to see if its day-to-day use is viable and if so, propose a switch from `builtin-mccs+glpk` to `builtin-0install` in opam 2.4 or 2.5 as it would fix most remaining solver timeouts and speedup every opam commands that use the solver (e.g. `opam install` or `opam upgrade`) by around 2 to 3 seconds each.
- [#5665](https://github.com/ocaml/opam/pull/5665): One remaining interogation stemming from the review was whether or not having a special case when `Bad_version` is raised with a older version, is necessary. In its current state, the PR does not special case and has a general enough message for it to include both older or newer incompatible versions. This was deemed acceptable.

### Discussion: how to handle the next/3.0 branch

Following up on the discussion from last week, we tried to detail how to do a smooth transition between 2.x to 3.0.

Draft of what could be our transition steps between 2.x and 3.0:
* Add support for the transition between 2.x to 3.0 in `opam-package-upgrade`
* Upgrade `opam-publish`, `opam-ed` and other plugins or tools using the opam library
* Create `ocaml-opam/opam-repository3` as a temporary test repository where the master branch is using the `3.0` format
  * Create an automatic upgrade tool that would take opam-repository master and transform it to its 3.0 format into opam-repository3 every couple of hours
  * Create an automatic downgrade tool to ensure the repository can be downgraded to its previous state (will be used later)
  * This repository would only be used during developement pre-alpha and maybe during the alpha phase and would be archived after
* During the beta/rc phase, add a new `3.0` branch to opam-repository, move the content of `opam-repository3` to it and add a redirection to it in master and opam2web for users of opam 3.0
* After the release, merge the `3.0` to master and move the old `master` branch to a `2.0` branch
  * Use the downgrade tool mentioned above to upgrade the `2.0` branch with new packages. If a new package absolutely requires a new feature, then mark it unavailable with a description stating the reason for the unavaibility. It isn't clear how long the downgrade tool would need to run.

## 2024-08-12

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Keryan ([@Keryan-dev](https://github.com/Keryan-dev)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

Raja will try to write a script to automatically retrieve all new PR & issue of the ocaml-opam repositories. This way we can  have an overview of what's new at a glance.

* [#6145](https://github.com/ocaml/opam/issues/6145) / [#6146](https://github.com/ocaml/opam/pull/6146) **(disable git shallow clone for sources)**: Raja will review it. It looks fine at a glimps.
* [#6148](https://github.com/ocaml/opam/issues/6148) **(OCaml 5 support on windows)**: this could be fixed using by duplicating the file and using dune to use one or the other depending on the current OCaml version. However this brought up the question of the whether we want to keep supporting OCaml 4.14 in view of the PRs wanting to use domains such as [#5966](https://github.com/ocaml/opam/pull/5966) and [#5877](https://github.com/ocaml/opam/pull/5877). The cost of maintaining an abstraction layer for OCaml 4 support is uncertain and subject to future discussion.
* [ocaml-opam/cache](https://github.com/ocaml-opam/cache) will be able to be archived once it is not used anymore in the 2.2 branch when [#6087](https://github.com/ocaml/opam/pull/6087) is merged

The issues up to #6148 and PRs up to #6146 didn't require further discussions

### Releases

Kate released opam-publish but had issues with opam-depext as the release script seems to be broken (see [ocaml/opam-repository#26334](https://github.com/ocaml/opam-repository/pull/26334))

### Triage old issues

A new routine was introduced. Each week we ask for an approximate number of older PR to review.

This week review list:
- [#5317](https://github.com/ocaml/opam/pull/5317) **(speedup opam list)**
- [#5665](https://github.com/ocaml/opam/pull/5665) **(mark packages unavailable when opam-version is unsupported)**
- [#5858](https://github.com/ocaml/opam/pull/5858) **(improve CONTRIBUTING.md)**
- [#5489](https://github.com/ocaml/opam/pull/5489) **(make all writes atomic)**
- [#6098](https://github.com/ocaml/opam/pull/6098) **(improve opam switch list-available)**

### Discussion: how to handle the next/3.0 branch

Things to figure out:
- How much things to we want to change?
- How to do the transition between 2.x to 3.0?
- How do we use branches and PRs to work effectively?

The discussion mostly centered on the latter point. Different solutions were discussed, such as:
- having just one 3.0 branch and potentially a meta issue to track the changes
- having just individual PRs that we keep rebasing against master and a meta PR or issue
- having individual PRs reviwed and merged in a 3.0 branch, a 3.0 branch rebased against master, then when we're ready, re-introduce each PRs individually against master (easy to do a diff of diffs)

Rebases against master in the 3.0 branch could be automated using Github Action (e.g. daily).

## 2024-08-05

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2024-07-29
Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### General
* Raja will take a look at the ICFP
* Kate propose to change meetings: less issues/PRs listing, more discussions
  * -> have a list of PRs/issues before the meeting
  * -> include ocaml-opam repositories too

### opam
* Issues
  * [#6111](https://github.com/ocaml/opam/issues/6111) **(merge pin and install):** too hard (needs a lot of specification) to add at current stage
  * [#6112](https://github.com/ocaml/opam/issues/6112) **(harmonise manpage highlights):** Easy first issue :)
  * [#6113](https://github.com/ocaml/opam/issues/6113) **(OpamSystem.link do not recreate a existing link):** in the todo list
  * [#6114](https://github.com/ocaml/opam/issues/6114) **(make opam admin a plugin):** in the todo list, related to [#6118](https://github.com/ocaml/opam/issues/6118), [#5960](https://github.com/ocaml/opam/issues/5960), [#5748](https://github.com/ocaml/opam/issues/5748), etc.
  * [#6118](https://github.com/ocaml/opam/issues/6118): related to [#6114](https://github.com/ocaml/opam/issues/6114)
  * [#6120](https://github.com/ocaml/opam/issues/6120) **(curl failure in Windows):** Windows curl is used instead of Cygwin one, David will take a look

* PRs
  * [#6115](https://github.com/ocaml/opam/issues/6115) **(remove opam & opam-admin packages):** good to go, merged

* Triage old issues & PRs: for future meetings we'll try to add PRs to the agenda that we think can be discussed quickly for a faster round of merge/review (focused on our own PRs, to remember what we've done).

### ocaml-opam
We also take a round on ocaml-opam projects:

* opam file format:
  * [opam-file-format#60](https://github.com/ocaml/opam-file-format/issues/60) **(make library thread safe):** ship the generated file, and if menhir is present, regenerate the file. Everyone is ok on the idea, needs to rely on dune
  * [opam-file-format#51](https://github.com/ocaml/opam-file-format/issues/51) **(replace make build with dune):** remove ocamlbuild, rely only on dune.
  * TODO: release a 2.2.0 with those PRs, and have 2.1.6 as a backward compatibility version with ocamlbuild.

* opam publish
  * [opam-publish#161](https://github.com/ocaml-opam/opam-publish/issues/161) **(add --exclude):** David will review it

* opam2web:
  * Stalling PRs and issues, there is numerous things to do

* ocaml-mccs:
  * [ocaml-mccs#24](https://github.com/ocaml-opam/ocaml-mccs/issues/24)**(switch selection of GLPK to dune virtual libraries):** david will one day will rebase
  * [ocaml-mccs#41](https://github.com/ocaml-opam/ocaml-mccs/issues/41)**(compilations fixes):** Needs a review
  * [ocaml-mccs#52](https://github.com/ocaml-opam/ocaml-mccs/issues/52)**(add missing conf-c++ to opam file):** instant review, merged

* opam-0install-solver
  * [opam-0install-sover#37](https://github.com/ocaml-opam/opam-0install-sover/issues/37)**(support for avoid-version):** need to be retested & rebased

* opam-depext:
  * [opam-depext#152](https://github.com/ocaml-opam/opam-depext/issues/152)**(improve opam 2.1+ message):** to update, and merge, Raja will do
  * [opam-depext#149](https://github.com/ocaml-opam/opam-depext/issues/149)**(fix build on bytecode-only systems):** instant review, merged
  * TODO: 1.2.2 release to do, once 152 merged

* opam-user-setup:
  * Look for moving it to ocaml-community, Raja will check for maintenance

* Camelus
  * Archive the repo, it is no more used

* opam-rt
  * Some test has been moved to opam reftests cram tests
  * Once all tests are ported, it can be archived
  * It won't be updated with new tests


## 2024-07-22
Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Keryan ([@Keryan-dev](https://github.com/Keryan-dev)), Raja ([@rjbou](https://github.com/rjbou))

* Issues
  * [#6097](https://github.com/ocaml/opam/issues/6097) **(opam install --check does not check recursively dependencies):** we want to check all dependency cone, current implem check sonly for direct dependencies
  * [#6101](https://github.com/ocaml/opam/issues/6101) **(opam install --deps only pinning):** does deps-only need to really pin the package, it doesn't seems. To check
  * [#6109](https://github.com/ocaml/opam/issues/6109) **(install packages on removal):** still discussing
  * [#6110](https://github.com/ocaml/opam/issues/6110) **(conflict message):** bug to fix, introduced by [#4373](https://github.com/ocaml/opam/issues/4373) fix

* PRs:
  * [#6098](https://github.com/ocaml/opam/issues/6098) **(opam sw list-available not display by default avoid-version/deprecated):** Raja to review, test to add
  * [#6100](https://github.com/ocaml/opam/issues/6100) **(avoid double symlink in archive cache):** to decide on it on day
  * [#6068](https://github.com/ocaml/opam/issues/6068) **(add missing link in archive cache, checksums listed in the opam file):** test green, Raja will do a last review
  * [#6102](https://github.com/ocaml/opam/issues/6102) **(polymorphic comparison on switch selections):** Seems good, Raja to review
  * [#6103](https://github.com/ocaml/opam/issues/6103) **(move admin hashes cache under opam root):** Almost ready to review, Kate will review once finished
  * [#6104](https://github.com/ocaml/opam/issues/6104) **(wget2, --content-disposition option removal):** On the idea, seems good, just need to check with Louis the origin of `--content-disposition`
  * [#6105](https://github.com/ocaml/opam/issues/6105) **(reftest filtering tag mechanism):** Main idea is to have quick reftests, to be able to run them locally. In the end, proposal to have only norepo step. Introduces the mechanism for later additions
  * [#6106](https://github.com/ocaml/opam/issues/6106) **(unhelpful conflicts message):** Raja to review
  * [#6107](https://github.com/ocaml/opam/issues/6107) **(download failures rework, part1):** draft, to take a look at, need to be updated to be complete, or splitted into 2 PRs to remove generic failures

* Discussion about public meetings
  * On September, we'll try to do a survey for usage + public meeting for next features
    * Add at ICFP talk a last slide to advertise the survey and public meetings
  * On opam dev meeting:
    * Current opam dev meeting are already public, but not advertised. Links are in ocaml.org, but hardly discoverable. Should we add it in the wiki ?
    * How can we share/communicate with the community? There is several opam channel on OCamllabs slack, discord channels, discussion on discuss, etc. It is hard for someone that want to become a maintainer to see how the team works. There is all the Github interactions, having a completely open channel is hard as there will be too much people (not interesting for all of them, or too many unrelated discussion in it)

## 2024-07-15

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Keryan ([@Keryan-dev](https://github.com/Keryan-dev)), Raja ([@rjbou](https://github.com/rjbou))

### New issues

We looked at all the newly opened issues up until #6095.  
*TOWRITE*

### New PRs

We looked at all the newly opened PRs up until #6094.  
*TOWRITE*

### Discussions

*TOWRITE*

## 2024-07-08

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues

We looked at all the newly opened issues up until #6075.  
*TOWRITE*

### New PRs

We looked at all the newly opened PRs up until #6069.  
*TOWRITE*

### Discussions

*TOWRITE*

## 2024-07-01

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2

Kate asked details on what was merged in the 2.2 branch during her vacation. The release PR was accepted and merged.
Kate will do the final (2.2.0) release today.

### New issues

We looked at all newly opened issues until #6061, nothing came out as critical or worth discussing in depth apart from:
- [#6052](https://github.com/ocaml/opam/issues/6052) **(warn when GNU patch is shadowed)** on which Kate noticed that [homebrew-core#174687](https://github.com/Homebrew/homebrew-core/pull/174687) doesn't seem to fix the issue in keg-only mode and she asked homebrew maintainers for help.

### New PRs

We looked at all newly opened PRs until #6055. Nothing much to say apart from that [#6054](https://github.com/ocaml/opam/pull/6054) and [#6055](https://github.com/ocaml/opam/pull/6055) could be good candidate for backports in 2.2.1.

### Discussions

#### Project boards

We discussed the utility of using Github Project boards and we agreed to stop using project board from 2.2.0 on and to use Milestones only instead.
We also decided to use the Milestone system instead of a single backport PR for backport releases, as-in: we would open PRs to backport in tendem with the main PR going in master. However this can be painful to deal with twice the amount of PRs so to aleviate the pain we would open both PRs but work only on the one going to master, wait for it to be ready to merge and then rebase the backport PR to make sure everything is fixed there too. This way we hopefully would only rebase the backport PR once.

Actionable:
- close all the Projects
- use Milestones to keep track of things we really want to do and we're sure is going in a given release, but we can always remove the open ones later if we couldn't make the cut before the release window.

#### Change in release cycle

We agreed on a time-based release cycle. For now we feel like one release every 6 months looks reasonable.
Raja noted that it would be best for the releases to be in October/April to avoid the added stress from the big holiday times

Given 6 months from now is right around the Chistmas period, we're wondering about doing a special early 2.3.0 release in October with an alpha release in September, if there are enough things merged in the next two months to warrant a 2.3 release.

Whether to branch at the alpha or at the RC, and how long the alpha cycle (outside of the early 2.3 release cycle) would be is still to be decided.

#### Things to discuss at the next meeting:
- plans for a public meeting
- discuss how to handle the `next`/`3.0` branch


## 2024-06-24

Present: David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

RC1 released last week, with end of release on Monday 17 (discuss).
Final release planned for the 1st July.
In the meantime, some issue appeared with Cygwin setup.exe launching on setup-ocaml that may need some adjustment for the final.
We also discussed how branching should be done:
* each PR is present in both master and branched, validated by CI on both
* bump version to 2.3~alpha~dev first, even if 2.2 fixed are merged afterwards


### New issues

* [#6025](https://github.com/ocaml/opam/issues/6025) **(install report (windows): conflict with dkml)**: We should have our proper opam.opam winget installer
* [#6030](https://github.com/ocaml/opam/issues/6030) **(spurious percent-encoding in output)**: Live debug in meeting, maybe introduced in 2.1, Raja will take a look
* [#6031](https://github.com/ocaml/opam/issues/6031) **(The per-switch installed cache's content is subtly different after an install vs. after a restore)**: We need to be sure to not keep positional information in `OpamFile.OPAM.t`, how it is stroed in the cache shouldn't affect opam file in the opam side usage.
* [#6035](https://github.com/ocaml/opam/issues/6035) **(Syntax for referring to environment variables in opam commands)**: Seems good option for simplification, to look at for opam 3 changes
* [#6038](https://github.com/ocaml/opam/issues/6038) **(opam pin add --edit --yes pauses before launching the editor)**: `--yes` shouldn't affect editor launch, but we can change the behaviour for when `OPAMEDITOR` is set, to open directly the file with that editor.
* [#6042](https://github.com/ocaml/opam/issues/6042) **(opam lock includes the host-arch and host-system packages)**: Long discussion about what is opam lock and how it should be. The new `host-*` packages complicates it and need more human work to rework the lock file. David proposed to have a plugin that generates a mutli-platform lock file, from calls to the solver instead of installed packages.
* [#6044](https://github.com/ocaml/opam/issues/6044) **(CI checks for API users)**: ack
* [#6048](https://github.com/ocaml/opam/issues/6048) **(opam pin is very slow on windows)**: What is slow is the first rsync done even in VCS pin, need investigation. Taja will take a look
* [#6049](https://github.com/ocaml/opam/issues/6049) **(opam layout upgrade from 2.2~alpha to 2.2~beta seems to delete empty switches)**: Needs more investigation, Raja will take a look

### New PRs

* [#6043](https://github.com/ocaml/opam/issues/6043) **(Synchronise opam file changes in opam-core.opam)**: Even if generated opam file is not the most perfect layout, looks good to Raja
* [#6045](https://github.com/ocaml/opam/issues/6045) **(Bump version to 2.3.0~alpha~dev)**: CI to fix + some updates. Bumpd version to 2.3 changed reftest output for some opam repo based tests
* [#6047](https://github.com/ocaml/opam/issues/6047) **(Restore signature of OpamStateConfig.opamroot)**: Good to go in 2.2, as it restores API compatibility. No need for an RC2 for that
* [#6051](https://github.com/ocaml/opam/issues/6051) **(Allowing packages to override default environment updates)**: o on the idea, to look at it more in details to a later time


## 2024-06-10

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Ryan ([@RyanGibb](https://github.com/RyanGibb))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

We are all ready for the 2.2.0~beta3 release, we just need to merge [#5457](https://github.com/ocaml/opam/pull/5457) **(opam root redirection in the presence of spaces on Windows)**. Kate will handle the rest of the release.

We're planning on releasing the rc1 later next week to give some time to people who want to test beta3 during the weekend and the final release is still planned for the 1st of July.

### new issues / PRs

- [#5987](https://github.com/ocaml/opam/issues/5987) **(ubuntu ppa is not available anymore)** we briefly talked about whether or not to maintain a new PPA repository, the same way e.g. docker would distribute more up-to-date versions of the software. Kate: "If we're going this way it could be better to have a full blown repository instead so it would make easier to also support distributions like Debian Stable." Since the default opam-repository now displays a warning when the binary is out-of-date so maybe more people could be redirected towards the install script instead. We're not sure what to do for now and will think more about it later.

## 2024-06-04

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- [#5923](https://github.com/ocaml/opam/issues/5923) / [#5972](https://github.com/ocaml/opam/pull/5972) **(badly quoted PKG_CONFIG_PATH)** the issue stays in the "For RC" column for now while a proper fix is being devised, and David will update the PR to fix the unwanted change of behaviour when reverting MANPATH. 
- [#5952](https://github.com/ocaml/opam/issues/5952) **(--cygwin-internal-install does not do anything from Cygwin Terminal)** David is hoping to open a PR that fixes that amongst other things very soon before the release at the end of the week.
- [#5494](https://github.com/ocaml/opam/pull/5494) **(remove unused/untested makefile targets)** was reviewed and merged right away. 
- [#5457](https://github.com/ocaml/opam/pull/5457) **(opam root redirection in the presence of spaces on Windows)** Kate will review it.
- [#5976](https://github.com/ocaml/opam/pull/5976) **(upgrade vendored OCaml to 4.14.2)** was reviewed right away, rebased ([sigh…](https://github.com/orgs/community/discussions/9288)) and marked as ready to merge.
- [#5983](https://github.com/ocaml/opam/pull/5983) **(no undefined variable warning when checking if a variable is defined)** Kate and Raja will review it.
- [#5984](https://github.com/ocaml/opam/pull/5984) **(parsing the output of curl can break on Windows)** Raja suggested to simply split stdout and stderr so the two do not get mixed up. Kate will take over this PR and implement that.

We also discussed items in the `2.2.0~rc1` column:
- [#5839](https://github.com/ocaml/opam/issues/5839) **(Cygwin depext doesn't fail on non-existent packages)** was moved to the "To keep on hand" column as it was judged not critical for the release.
- [ocaml/setup-ocaml#794](https://github.com/ocaml/setup-ocaml/pull/794) **(update setup-ocaml to opam 2.2)** Kate thinks the Windows PR for opam-repository is going to be merged soon and wondered if the flexdll error seen in setup-ocaml could be due to that branch. David doesn't think so but will double-check just in case.
- The rest of the issues in the RC column were minor and did not require discussion.

### new issues / PRs

- [#5978](https://github.com/ocaml/opam/issues/5978) / [#5979](https://github.com/ocaml/opam/pull/5979) **(new API for OpamUrl)** the PR is not necessary for opam 2.2 as the issue in opam-repo-ci got resolved on their end (docker image got corrupted), but we'll have a look again after the release.
- [#5982](https://github.com/ocaml/opam/pull/5982) **(depexts for nix)** David did a presentation of the work. We will look at it in more detail once opam 2.2 is out.
- [#5981](https://github.com/ocaml/opam/pull/5981) **(TRUSTCACHE environment variable)** Kate doesn't think this should be a environment variable as such variable is hidden and the wanted behaviour becomes hard to reason about, instead an explicit option for opam admin cache seems better. David concurs. Raja was a bit more on the fence about it, as it would display the potentially foot-gun option to users more prominently. We will discuss about it again once opam 2.2 is out.

## 2024-05-27

Present: Alpha ([@moyodiallo](https://github.com/moyodiallo)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

We discussed the upcoming `2.2.0~beta3` release (last beta before the RC) and agreed to tentatively push it to late next week (6th or 7th of June) to make sure the last RC does not come with huge changes and to finish some of substantial PR.

This would put `2.2.0~rc1` to be released on Monday 17th of June, and a final release two weeks later on the Monday 1st of July to make sure everyone has had time to test the Release Candidate.

- [#5835](https://github.com/ocaml/opam/issues/5835) / [#5963](https://github.com/ocaml/opam/pull/5963) **(improve Git-for-Windows opam init menu)** Raja will review it.
- [#5923](https://github.com/ocaml/opam/issues/5923) / [#5972](https://github.com/ocaml/opam/pull/5972) **(badly quoted PKG_CONFIG_PATH)** David opened a PR but this is not the final fix so the PR was moved to the beta3 column temporarily while the issue was moved to the rc column while waiting final decision from David. The PR was reviewed by Raja. Kate will rebase and update the tests.
- [#5952](https://github.com/ocaml/opam/issues/5952) **(--cygwin-internal-install does not do anything from Cygwin Terminal)** David has a WIP branch, which he hopes to open a PR for, next week.
- [#5494](https://github.com/ocaml/opam/pull/5494) **(remove unused/untested makefile targets)** was moved to beta3 since it should be ready to merge. Raja will review it.
- [#5457](https://github.com/ocaml/opam/pull/5457) **(opam root redirection in the presence of spaces on Windows)** was moved to beta3 since it's a significant change that test users have hit already. Raja will update it for next week.

We also discussed items in the `2.2.0~rc1` column:
- [#5734](https://github.com/ocaml/opam/issues/5734) / [#5789](https://github.com/ocaml/opam/pull/5789) **(add Windows to the release script)** Kate looked at ReactOS but it sadly the x86_64 version isn't stable or complete enough for use in-place of Windows to build the release binaries.
- [#5839](https://github.com/ocaml/opam/issues/5839) **(Cygwin depext doesn't fail on non-existent packages)** should not be critical for the release. Leaving in the RC column while waiting for input from David.
- The rest of the issues in the RC column were minor and did not require discussion.

We also hope to have finished writing a submission for the [OCaml 2024 workshop](https://icfp24.sigplan.org/home/ocaml-2024#Call-for-Papers) before the deadline on Thursday 30th of May.

### new issues

- [#5971](https://github.com/ocaml/opam/issues/5971) **(assertion failure in OpamDownload in opam-repo-ci on arm32)** looks serious and reproducible in opam-repo-ci. We are surprised at why this would fail only on arm32 and not x86_32. Kate will try to investigate.
- [#5973](https://github.com/ocaml/opam/issues/5973) **(TODO: clean "last-env" file)** is a simple TODO after the merge of [#5973](https://github.com/ocaml/opam/issues/5973)
- [#5974](https://github.com/ocaml/opam/issues/5974) **(discussion on namespaces)** this feature request might be good. We'll be able to think about it deeper after the release of opam 2.2.0.

## 2024-05-23

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

Kate released 2.1.6 last week.

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- [#5823](https://github.com/ocaml/opam/issues/5823) / [#5962](https://github.com/ocaml/opam/pull/5962) **(last-env files should be stored outside the switch)** Alpha opened the PR. We discussed whether or not to clean the new directory when doing `opam clean -a` and decided to leave it there for now and think about cleaning it later for 2.2.1. Raja will review it.
- [#5835](https://github.com/ocaml/opam/issues/5835) / [#5963](https://github.com/ocaml/opam/pull/5963) **(improve Git-for-Windows opam init menu)** David opened the PR. Raja will review it.
- [#5923](https://github.com/ocaml/opam/issues/5923) **(badly quoted PKG_CONFIG_PATH)** David is hoping to open a PR with a fix today.
- [#5927](https://github.com/ocaml/opam/pull/5927) **(bypass lint warning 41 when under pkg:installed)** Kate tried to have a complete version last week that tried to match the formula from the depends/depopts and make it match each filter that use `pkg:installed` but it turned out to be harder than expected. In the David pushed a version that tried to detect only the definitely wrong use of package variables when `pkg` is neither in `depends` or `depopts` and `pkg:installed` is used. Raja will review it.

Kate and Raja will discuss possibilities of a 2.2.0\~beta3 release at Monday's meeting.  
We also discussed items in the 2.2.0~rc1 column:
- Kate had look at porting setup-ocaml in [ocaml/setup-ocaml#794](https://github.com/ocaml/setup-ocaml/pull/794) together with [@hhugo](https://github.com/hhugo). Opam itself works fine and the compiler gets compiled just fine with [David's PR](https://github.com/ocaml/opam-repository/pull/25861) but it fails when compiling dune. David thinks it might be an issue in flexdll ([ocaml/flexdll#137](https://github.com/ocaml/flexdll/issues/137)) but we've been unable to reproduce locally so far. David will have a look.
- [#5457](https://github.com/ocaml/opam/pull/5457) **(opam root redirection in the presence of spaces on Windows)** we discussed the changes and wondered what would be the best place to have this redirected path to. David noted that `C:\` does not need admin right to write in, so we could use `C:\opam`
- [#5734](https://github.com/ocaml/opam/issues/5734) / [#5789](https://github.com/ocaml/opam/pull/5789) **(add Windows to the release script)** Kate isn't sure how possible it's going to be to do before the release given how tedious and resource hungry setting up a local reproducible Windows image is and how slow the whole process becomes.
- [#5800](https://github.com/ocaml/opam/issues/5800) / [#5906](https://github.com/ocaml/opam/pull/5906) **(provide a PowerShell installer script)** Kate restarted the work and tested it locally. She's hoping to finish a first version of it before the next meeting.
- [#5494](https://github.com/ocaml/opam/pull/5494) **(remove unused/untested makefile targets)** Kate updated it. Raja will review it.
- [#5721](https://github.com/ocaml/opam/issues/5721) **(software heritage fallback fails in some circumstances)** Kate tested a couple of things locally and there seems to be a problem with wget2 as wget seems to works.
- [#5824](https://github.com/ocaml/opam/issues/5824) **(opam update completely reloads repositories)** we don't think it's possible to do before the release in a state that isn't unstable, so we moved it to the "To keep on hand" column.
- [#5883](https://github.com/ocaml/opam/pull/5883) **(Windows-inspired tweaks to the UI)** we moved it to the "Keep on hand" column and added a note to extract a small part of it that shows a status message when opam is extracting a tarball as it is slower on Windows.

### new issues

- [#5952](https://github.com/ocaml/opam/issues/5952) **(--cygwin-internal-install does not do anything from Cygwin Terminal)** was moved to do before beta3. David is on it.
- [#5954](https://github.com/ocaml/opam/issues/5954) **(error messages show OCaml exceptions)** we agreed it could be improved. We'll look into it after the release of 2.2.0.
- [#5955](https://github.com/ocaml/opam/issues/5955) **(improve opam init messages on Windows)** comes from someone who tested the Windows PR for opam-repository and got confused at some of the messages during opam init. We'll improve it but maybe for 2.2.1 as it is not critical.
- [#5956](https://github.com/ocaml/opam/issues/5956) **(investigate patch from FreeBSD ports)** Kate noticed a couple of patches in FreeBSD on opam that we could take before the release (update the compiler and import the `CC` environment variable)
- [#5958](https://github.com/ocaml/opam/issues/5958) **(merge make cold and release script)** Kate noticed that again during the release of 2.1.6. She thinks the required change is a bit involved but would like to look into it after the release of 2.2.0.
- [#5965](https://github.com/ocaml/opam/issues/5965) **(OPAMROOT=/tmp/ redirects to C:\tmp on Windows)** Kate noticed this and got confused. We agreed to look into adding a warning when this style of path is used on Windows but it is not critical for the release.
- [#5967](https://github.com/ocaml/opam/issues/5967) **(opam-repository Windows PR leads to "Cannot find topfind")** This is yet another experience report (wohoo!) from people trying the Windows PR for opam-repository. David will have a look at it.
- [#5968](https://github.com/ocaml/opam/issues/5968) **(bubblewrap is broken on the latest Ubuntu)** We're not sure what opam could do about this. Kate thinks the bubblewrap should be fixed in Ubuntu and will have a look at contacting the maintainers.
- [#5969](https://github.com/ocaml/opam/issues/5969) **(Set console to UTF-8 on Windows)** with cmdliner 1.3.0 coming, pager will work out-of-the-box on Windows but weird characters will be displayed. To fix that we should call the correct Windows API functions at the start of the program. Kate will do this today.

### new PRs

- [#5960](https://github.com/ocaml/opam/pull/5960) **(opam admin migrate-extrafiles)** Hannes has been busy trying to get rid of md5 in opam-repository recently and one thing that ties into that is extra-files (that also happens to be more annoying to support for conex), so he created a new admin command to migrate off of extra-files for opam-repository. We wondered if the whole admin subcommand could be split into its own plugin to encourage frequent updates but we aren't sure.
- [#5966](https://github.com/ocaml/opam/pull/5966) **(multicore opam update experiment)** Kate experimented with OCaml5 on Windows and got encouraging results but the changes are too experimental for the release. However some fixes like the build fix when using OCaml 5 on Window could be split off and applied before the release.

## 2024-05-13

Present: Alpha ([@moyodiallo](https://github.com/moyodiallo)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- We briefly discussed the upcoming blog post for Windows [ocaml/platform-blog#99](https://github.com/ocaml/platform-blog/pull/99)
- [#5741](https://github.com/ocaml/opam/issues/5741) **(opam update takes 10mins on Windows)** Kate restarted from a new fresh branch to focus on the required API changes first hoping it would make the whole change easier. Per last week's meeting, the issue was moved to the "To keep on hand" column but is still being worked on.
- [#5817](https://github.com/ocaml/opam/issues/5817) / [#5908](https://github.com/ocaml/opam/pull/5908) **(opam install --deps-only performance regression)** Raja will review it right after the meeting.
- [#5921](https://github.com/ocaml/opam/pull/5921) **(downloading URLs with invalid filename)** We discussed the remaining questions. Raja approved it and we merged it.
- [#5823](https://github.com/ocaml/opam/issues/5823) **(last-env files should be stored outside the switch)** Alpha is on it this week.
- [#5835](https://github.com/ocaml/opam/issues/5835) **(improve Git-for-Windows opam init menu)** David is on it
- [#5923](https://github.com/ocaml/opam/issues/5923) **(badly quoted PKG_CONFIG_PATH)** David is on it
- [#5930](https://github.com/ocaml/opam/pull/5930) **(opam init --cygwin-extra-packages)** Raja tested and did a review. Kate would like to test it before merging.
- [#5830](https://github.com/ocaml/opam/pull/5830) **(small tweaks to internal Cygwin setup)** This PR was only blocked by the first commit that had to be moved to do for later. David rebased it and marked it ready to review.
- [#5935](https://github.com/ocaml/opam/pull/5935) / [#5925](https://github.com/ocaml/opam/issues/5925) / [#5926](https://github.com/ocaml/opam/issues/5926) **(fix reversal of environment updates)** Raja reviewed it and made a branch with fixup commits. David is rebasing it.
- [#5927](https://github.com/ocaml/opam/pull/5927) **(bypass lint warning 41 when under pkg:installed)** David is on it

### new issues

- [#5945](https://github.com/ocaml/opam/issues/5945) / [#5946](https://github.com/ocaml/opam/pull/5946) **(README: instruction on how to pin opam is not right)** We noted that the instruction in the README aren't really clear on what they are trying to achieve (local build vs. install in general)
- [#5947](https://github.com/ocaml/opam/issues/5947) **(opam install --formula don't set root packages)** We discussed the purpose of the `roots` field for packages that are already listed in the switch invariant. Details can be found [here](https://github.com/ocaml/opam/issues/5947#issuecomment-2107813657).
- [#5948](https://github.com/ocaml/opam/issues/5948) **(lint check for "<string> = <string>" in filters)** The idea was generally accepted. Raja noted that we should make sure the strings are indeed constant and do not contain any variable interpolation.
- [#5949](https://github.com/ocaml/opam/issues/5949) / [#5950](https://github.com/ocaml/opam/pull/5950) **(change the value of arch on 32bit kernel in a 64bit machine)** The PR fixes the issue as noted but we aren't quite sure this is the behaviour that we want yet and it should not be a regression so it isn't planned to be merged before 2.2.0.
- [#5951](https://github.com/ocaml/opam/issues/5951) **(lint check use of package variables where disallowed)** Raja noted that there is a warning that does that already (W29). However this warning is not checking `depexts` which was the problem encountered and the documentation can still be improved.

## 2024-05-07

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

The meeting ran longer than usual once again (1h30) and was more free-form than the usual per-issue discussions.

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- [#5741](https://github.com/ocaml/opam/issues/5741) **(opam update takes 10mins on Windows)** Kate did resume the work yesterday and the code is hard deal with with due to the way the code for the VCSs and HTTP repositories are abstracted out. Given how the branch is growing in size and with the relatively small amount of time remaining before the wanted release date of beta3, we're considering moving this item to 2.3 (which thanks to a change in the release schedule of opam should come pretty soon after 2.2). 2.2.1 is not conceivable given the degree of change in the API and the change to the way opam works internally. Kate will continue working on it but it is no longer a hard requirement for 2.2.
- [Users are asking](https://discuss.ocaml.org/t/ann-opam-2-2-0-beta2/14461/2) on different platforms about the promised blog post about testing opam 2.2.0~beta2 on Windows. We discussed about reviews on David's pre-draft PR on opam-repository and the blog post will be written by David as soon as the draft PR is updated and opened in the upstream opam-repository.
- [#5835](https://github.com/ocaml/opam/issues/5835) **(improve Git-for-Windows opam init menu)** To fix this issue, David would like to change how opam init works a bit more than expected. We discussed the use of the `sys-pkg-manager-cmd` option, which we want to keep. The discussed changes were received positively.
- It was asked who would do the CI for Windows for opam-repository and Kate said she would do it during the rc phase.
- We discussed different preferred target date for the releases. We landed on a tentative 27th of May for beta3 and 10th of June for rc1.

### opam 2.1.6

We agreed on starting the release process for opam 2.1.6 (see [#5870](https://github.com/ocaml/opam/pull/5870)). Kate will finish the PR up and Raja will review.

## 2024-05-02

Present: Alpha ([@moyodiallo](https://github.com/moyodiallo)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Ryan ([@RyanGibb](https://github.com/RyanGibb))

The meeting ran longer than usual (2 hours). Ryan and Kate met at the mirageOS retreat last week.

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- [#5741](https://github.com/ocaml/opam/issues/5741) **(opam update takes 10mins on Windows)** Kate will be able to resume the work on this on Monday
- [#5755](https://github.com/ocaml/opam/issues/5755) / [#5919](https://github.com/ocaml/opam/pull/5919) **(weird behaviours of opam tree --test --doc)** Kate opened a PR to fix this ([#5919](https://github.com/ocaml/opam/pull/5919)) a few weeks ago. Kate needs to add a test. Raja will review it.
- [#5800](https://github.com/ocaml/opam/issues/5800) / [#5906](https://github.com/ocaml/opam/pull/5906) **(PowerShell script installer)** was moved to finish before the RC as another method of installation (winget) is now available.
- [#5816](https://github.com/ocaml/opam/issues/5816) / [#5904](https://github.com/ocaml/opam/pull/5904) **(jobs variable reset does not work when upgrading from 2.0 via 2.1)** Kate noted that her fix isn't quite correct in all cases (see [comment](https://github.com/ocaml/opam/pull/5904#issuecomment-2091413673)), she will update the PR to update the root version as well. Raja will do a review.
- [#5817](https://github.com/ocaml/opam/issues/5817) / [#5908](https://github.com/ocaml/opam/pull/5908) **(opam install --deps-only performance regression)** Kate still needs to explain the fix in the PR description, and Raja will review the required PR to merge before ([#5909](https://github.com/ocaml/opam/pull/5909))
- [#5830](https://github.com/ocaml/opam/pull/5830) **(small tweaks to internal Cygwin setup)** David is still on it
- [#5838](https://github.com/ocaml/opam/issues/5838) **(env revert issues on Windows)** David is still on it
- [#5823](https://github.com/ocaml/opam/issues/5823) **(last-env files should be stored outside the switch)** Alpha offered to do it. From the two options offered, the one that uses `OPAMROOT` instead of `/tmp` was preferred.
- [#5835](https://github.com/ocaml/opam/issues/5835) **(improve Git-for-Windows opam init menu)** David is still on it
- [#5920](https://github.com/ocaml/opam/issues/5920) **(opam tree --{test,doc} --no-switch doesn't work)** is a TODO extracted from [#5755](https://github.com/ocaml/opam/issues/5755). Kate had a quick look but couldn't see the problem. Raja will have a look at it.
- [#5921](https://github.com/ocaml/opam/pull/5921) **(downloading URLs with invalid filename)** Kate wondered if it could be related to [#5939](https://github.com/ocaml/opam/issues/5939) and if the filename couldn't be static instead. David argued that it all depends on every usage of the function and that it would complicate things a little. Kate approved it on the basis of the current PR being an improvement. Raja will review it.
- [#5923](https://github.com/ocaml/opam/issues/5923) **(badly quoted PKG_CONFIG_PATH)** David understands the issue and will work on it.
- [#5930](https://github.com/ocaml/opam/pull/5930) **(opam init --cygwin-extra-packages)** Has been reviewed and approved by Kate and David. Raja wants to have a look before merging.
- [#5935](https://github.com/ocaml/opam/pull/5935) / [#5925](https://github.com/ocaml/opam/issues/5925) / [#5926](https://github.com/ocaml/opam/issues/5926) **(fix reversal of environment updates)** David is working on it
- [#5941](https://github.com/ocaml/opam/issues/5941) / [#5943](https://github.com/ocaml/opam/pull/5943) **(switch import from 2.1 doesn't work)** Is a 2.2 regression and the PR should be ready to go. Raja will review it.
- [#5927](https://github.com/ocaml/opam/pull/5927) **(bypass lint warning 41 when under pkg:installed)** This is required to make the compiler PR pass the linter and was added to the beta3 column.

The idea to propose a talk about opam 2.2 at the [OCaml 2024 workshop](https://icfp24.sigplan.org/home/ocaml-2024#Call-for-Papers) was raised, but no strong commitment yet.

### new issues

- [#5914](https://github.com/ocaml/opam/issues/5914) **(self-extracting extra-source)** The idea was broadly positively accepted. David wondered if we could also have a similar option to extract other package sources in a directory. Kate wondered if we could also have an option for git submodules.
- [#5918](https://github.com/ocaml/opam/issues/5918) **(--dry-run modifies the file system)** Raja had a look at this and subcommands other than opam switch also exhibit this behaviour. She'll have a look at this.
- [#5929](https://github.com/ocaml/opam/issues/5929) **(opam show --field without quotes)** Raja noted that the behaviour already exists but is not consistent (see [comment](https://github.com/ocaml/opam/issues/5929#issuecomment-2090607111)). We'd like to fix this at some point.
- [#5931](https://github.com/ocaml/opam/issues/5931) **(missing --update-invariant hint)** looks like a UI problem. We'll have a look at it when we have the time.
- [#5932](https://github.com/ocaml/opam/issues/5932) **(add checksum to opam files)** Similar to `opam admin add-constraint` we could add an admin subcommand to add a checksum to a package in a repository.
- [#5933](https://github.com/ocaml/opam/issues/5933) **(opam switch import doesn't set invariant)** Is indeed a bug in 2.2 still. Raja will look at it.
- [#5934](https://github.com/ocaml/opam/issues/5934) **(opam upgrade --fixup leaves packages to be upgraded)** We wondered if the behaviour still exists in 2.1.5 or 2.2 given the solver was upgraded since 2.1.2.
- [#5936](https://github.com/ocaml/opam/issues/5936) **(opam install doesn't do necessary upgrade of ocaml-system)** is an issue that happened during the mirageOS retreat. We believe the code for this in opam upgrade was added in 2.1 but we can't remember which PR did it. We'll have a look at it to see if it can be extended to opam install.
- [#5939](https://github.com/ocaml/opam/issues/5939) **(pin-depends removes part of the content)** is an issue encountered by Leandro at the mirageOS retreat. It turned out to be fixed by a 2 years old PR that we haven't merged because it wasn't critical at the time and added a bit of complexity to the code.
- [#5940](https://github.com/ocaml/opam/issues/5940) **(remove use of coreutils on macOS in CI)** is just a TODO extracted from discussion in [#5938](https://github.com/ocaml/opam/pull/5938).

### new PRs

- [#5922](https://github.com/ocaml/opam/pull/5922) **(package installed state written upon failure)** for now is just a PR adding a test showing the faulty behaviour. David will have a look if it's worth doing in 2.2. It was added in the "keep on hand" column.
- [#5928](https://github.com/ocaml/opam/pull/5928) **(relax lint error 31 for non-tautological dependencies)** there is a work around in the compiler PR so it is not strictly necessary for 2.2 but David would like to have this fixed at some point.
- [#5942](https://github.com/ocaml/opam/pull/5942) **(NixOS depexts support)** Ryan presented his PR and explained the challanges of Nix compared to other mutable system package managers. David mentioned a complementary solution based on opam packages which would require a change in the sandbox to be viable. The PR was tagged as WIP and we'll rediscuss it when the solution has been a little more ironed-out.

## 2024-04-08

Present: Alpha ([@moyodiallo](https://github.com/moyodiallo)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Ryan ([@RyanGibb](https://github.com/RyanGibb))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

All the remaining issues and PRs for 2.2.0~beta2 have been fixed/merged so we are ready to release it. Kate offered to handle the release.

We triaged the issues that were tagged to do after beta2 to a new beta3 column on the board:
- [#5741](https://github.com/ocaml/opam/issues/5741) **(opam update takes 10mins on Windows)** is important for the final release as we do not want Windows users to get annoyed waiting 10mins on each opam update or init, and the amount of work to fix this is fairly substantial so it should be done sooner rather than later to catch any potential bugs introduced by the upcoming fix. This will be done by Kate.
- [#5755](https://github.com/ocaml/opam/issues/5755) **(weird behaviours of opam tree --test --doc)** is a bug in a feature introduced in 2.2 and we'd like to fix it before the release. Kate will also be able to mentor Ambre in the upcoming two weeks so we are pretty confident the issue will have a fix fairly soon.
- [#5800](https://github.com/ocaml/opam/issues/5800) / [#5906](https://github.com/ocaml/opam/pull/5906) **(PowerShell script installer)** we'd like to provide a way for Windows users an easy way to install the latest beta before the final release of 2.2 and iron out any kinks of it. David will have a look at improving the initial draft script. The choice towards a PowerShell script instead of a windows installer was made during the [February 5th dev meeting](https://github.com/ocaml/opam/wiki/2024-Developer-Meetings#2024-02-05)
- [#5816](https://github.com/ocaml/opam/issues/5816) / [#5904](https://github.com/ocaml/opam/pull/5904) **(jobs variable reset does not work when upgrading from 2.0 via 2.1)** Raja will review the PR.
- [#5817](https://github.com/ocaml/opam/issues/5817) / [#5908](https://github.com/ocaml/opam/pull/5908) **(opam install --deps-only performance regression)** Kate explained the fix but the code is tricky so she will update the PR description to explain what the PR does.
- [#5830](https://github.com/ocaml/opam/pull/5830) **(small tweaks to internal Cygwin setup)** David is planning to finish the PR so it was added to the beta3 column
- [#5838](https://github.com/ocaml/opam/issues/5838) **(env revert issues on Windows)** David plans to work on it
- [#5823](https://github.com/ocaml/opam/issues/5823) **(last-env files should be stored outside the switch)** David plans to work on it
- [#5835](https://github.com/ocaml/opam/issues/5835) **(improve Git-for-Windows opam init menu)** should be easy to do and would remove an annoyance for Windows users.

The rest of the issues in the 2.2 project were deemed non-essential for beta3 and were left in the For RC column for now.

### new issues

- [#5910](https://github.com/ocaml/opam/issues/5910) **(rounding issue on the debug timings)** The issue is clearly a bug. David noticed it's a rounding error as `Printf.printf "%f"` does round the number up but in this particular case we want to round down. The fix will be available soon and should be a one-line fix.
- [#5911](https://github.com/ocaml/opam/issues/5911) **(capricious solver with avoid-version)** We discussed different solutions and potential causes to this issue. One possible solution could be to add extra weight for the solver to the compiler package so as to avoid downgrades. Another solution could be to detect for each packages preprocessed for the solver, if it is flagged as avoid-version, remove the avoid-version handling if a dependency (e.g. the compiler) also flagged with avoid-version is already installed.

### new PRs

- [#5907](https://github.com/ocaml/opam/pull/5907) **(falsely triggered recompilation of unchanged packages)** The API change done by the PR isn't satisfactory. After some discussion an alternative could be to not change `effective_part` but instead make name and version equal if both aren't set already, in `effectively_equal`. Kate will do the change.
- [#5909](https://github.com/ocaml/opam/pull/5909) **(benchmark opam install --deps-only)** is to be merged before [#5908](https://github.com/ocaml/opam/pull/5908) **(opam install --deps-only performance regression)** to check the PR fixes the issue. This was added to the beta3 column.

## 2024-04-02

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- Cygwin 3.5.2 **(release of cygwin fixing the regressions making it impossible to compile OCaml)** 3.5.2 wasn't released last month. We might send another email to the cygwin mailing-list as locking the version of cygwin for the internal cygwin doesn't seem to work. Kate noticed that we're not really saying the internal version of Cygwin is highly recommended so she opened [#5903](https://github.com/ocaml/opam/pull/5903) to make that clearer.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** is waiting for a review from Raja
- [#5840](https://github.com/ocaml/opam/pull/5840) **('+' in package names clashes with opam syntax)** is currently being rebased by Raja and will be merged after.
- [#5061](https://github.com/ocaml/opam/issues/5061) **(git source --dev changed to use --depth=1)** Raja did a review and the PR needs some changes. We wondered if `?full_fetch` should be passed explicitly or omitted. No consensus on that was found.

Kate spent most of last week working on [#5892](https://github.com/ocaml/opam/pull/5892) **(use ocaml-patch instead of GNU patch)**. However it is too drastic of a change to be integrated into 2.1.6, so instead we could use [#5893](https://github.com/ocaml/opam/pull/5893) **(warn if GNU patch isn't found)** as a stop gap for 2.2.0~beta2 and 2.1.6, then think about [#5892](https://github.com/ocaml/opam/pull/5892) again for 2.2 because [#5741](https://github.com/ocaml/opam/issues/5741) **(opam update takes 10mins on Windows)** (slotted for 2.2) requires an OCaml diff implementation anyway.

### new PRs

* [#5900](https://github.com/ocaml/opam/pull/5900) **(benchmark OpamSystem.read)** this change is required to show the result of [#5896](https://github.com/ocaml/opam/pull/5896) **(speedup OpamSystem.read)**. This was reviewed and merged right away.
* [#5899](https://github.com/ocaml/opam/pull/5899) **(disable Software Heritage fallback)** was discussed in the past and was planned to do before the 2.2 release. The change is a one-liner so it was reviewed and merged right away.
* [#5896](https://github.com/ocaml/opam/pull/5896) **(speedup OpamSystem.read)** is required for [#5892](https://github.com/ocaml/opam/pull/5892) **(use ocaml-patch instead of GNU patch)** so the new diff implementation doesn't loose too much performance compared to GNU diff. We discussed different options as the code in its current form isn't thread-safe. Further performance analysis showed a 10% speedup using the thread-unsafe code, 8% when using a fixed size buffer and no intermediate bytes buffer and no improvement using `in_channel_length`.

### new issues

* [#5898](https://github.com/ocaml/opam/issues/5898) **(no newline at the end of lock files)** is an issue also observed in opam-publish. Kate believes it changed with the introduction of opam-file-format's `FullPos` submodule in [#4298](https://github.com/ocaml/opam/pull/4298) but isn't sure. Raja thought that it could be [#4302](https://github.com/ocaml/opam/pull/4302) that introduced it, as lock uses *with preserved format* write function. A check need to be done.
* [#5901](https://github.com/ocaml/opam/issues/5901) **(mention log/-vv/--debug on failing commands)** is a common ask from us when someone submit a bug-report so mentioning these debug options seem like a good idea, however it should be concise enough to avoid bloating the output.
* [#5902](https://github.com/ocaml/opam/issues/5902) **(a potential issue with git caching to debug)** is a split from [#5061](https://github.com/ocaml/opam/issues/5061) to be tracked independently.

### misc

[Github introduced some mac arm64 machines](https://github.blog/changelog/2024-01-30-github-actions-introducing-the-new-m1-macos-runner-available-to-open-source/) that we might want to use on the CI matrix. It might also be useful to automate the release process as the current process requires a mac arm64 host. We wondered if those machine can be trusted. We'll think about it again at some point in the future.

## 2024-03-25

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), David ([@dra27](https://github.com/dra27)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Leandro ([@leostera](https://github.com/leostera))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** Raja applied some changes (test, formatting), David will take a look and it should be good to go.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** David is hoping to have the PR updated in the next couple of days
- [#5840](https://github.com/ocaml/opam/pull/5840) **('+' in package names clashes with opam syntax)** Raja reviewed it, there are a couple of changes to be done. She volunteered to do them.
- Cygwin 3.5.2 **(release of cygwin fixing the regressions making it impossible to compile OCaml)** there has been one commit this week. Kate noted that the main Cygwin maintainer seems to release every Tuesday so she's hoping it will be released tomorrow. 
- [#5061](https://github.com/ocaml/opam/issues/5061) **(git source --dev changed to use --depth=1)** Alpha almost finished, there is just one more test to add and change their order so that the changes can be better seen in the git history, then Raja will review it and it should be good to go.

If all goes well we're on track to release 2.2.0~beta2 this week.

Kate is planning to work on a fix for [#5741](https://github.com/ocaml/opam/issues/5741)/[#5648](https://github.com/ocaml/opam/issues/5648) **(use ocaml-tar to speedup opam update on Windows)** and she's hopping to be able to open a draft PR by next week.

### new PRs

* 3 possible fixes for the issue described in [#5891](https://github.com/ocaml/opam/pull/5891) **(revert use of git apply to apply patches)**:
  * [#5893](https://github.com/ocaml/opam/pull/5893) **(detect if the patch command is GNU patch)** could be reasonable to have in 2.1.6 but there are concerns on whether or not this is future proof (e.g. different distros could change the name given by `patch --version`). We also wondered if we should check for the version number to fix [#3782](https://github.com/ocaml/opam/issues/3782) but it doesn't seem worth it as the issue itself is non-critical and it would complexify an already brittle check.
  * [#5894](https://github.com/ocaml/opam/pull/5894) **(use git diff instead of the system diff command)** uses the standardized output from git diff to feed it to non-GNU patch command. The downside of this is that opam would now require git. However we could fallback on diff if git is not available.
  * [#5892](https://github.com/ocaml/opam/pull/5892) **(use ocaml-patch)** this requires a release from ocaml-patch but Kate got the necessary rights on the repository from Hannes to do it if needed. While being the most invasive change, this also brings an implementation of diff which is needed to fix [#5741](https://github.com/ocaml/opam/issues/5741)/[#5648](https://github.com/ocaml/opam/issues/5648) to diff between two tarballs and between one tarball and one directory. This change is restricted to opam update where the input and output are controlled so the change is actually not as invasive as it first seems. This PR received in the end a moderately more positive approval than the others for now. Kate will push this PR further this week.

Since we want some kind of fix for this for 2.1.6, we would like to release it in 2.2.0~beta2 so that it gets as much time for testing as possible. Kate will work on finishing up [#5892](https://github.com/ocaml/opam/pull/5892) **(use ocaml-patch)** this week and release a new version of ocaml-patch.

## 2024-03-19

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), David ([@dra27](https://github.com/dra27)), Alpha ([@moyodiallo](https://github.com/moyodiallo))

### opam 2.2 ([kanban board](https://github.com/ocaml/opam/projects/2))

- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** Raja did a review and will do the modifications during the week.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** David is hoping to finish it soon.
- [#5840](https://github.com/ocaml/opam/pull/5840) **('+' in package names clashes with opam syntax)** Raja will do a review this week.
- Cygwin 3.5.2 **(release of cygwin fixing the regressions making it impossible to compile OCaml)** there was a commit in the 3.5 branch this week and we're all hoping for a release sometime next week. If that doesn't happen we can always specifically require an older version of Cygwin when installing cygwin internally and do an announcement for users who will use an external cygwin.
- [#5061](https://github.com/ocaml/opam/issues/5061) **(git source --dev changed to use --depth=1)** Alpha is almost done and asked a few questions regarding the new expected behaviour of opam source and the internals of the opam-repository library.

### new issues

- [#5881](https://github.com/ocaml/opam/issues/5881) **(record git commit of pin-depends in lockfiles)** it looks like a genuine bug and this could be the new behaviour without even having to add an option.
- [#5884](https://github.com/ocaml/opam/issues/5884) **(gradually cleanup build directory)** Kate will implement this at some point in the future for opam 2.3. We discussed what should `<pkg>:build` become and we're not sure what its original intent was given its current behaviour. We could implement a check to see if this variable is used and not delete the directory if that's the case, but users could still use `opam var <pkg>:build` somewhere in the build. Removing each directories sequentially after the install could be a solution to not have to deal with this variable.
- [#5886](https://github.com/ocaml/opam/issues/5886) **(check patches during opam lint --check-upstream)** the feature request sounds good on its own, however after some discussion we discovered [#5400](https://github.com/ocaml/opam/pull/5400) caused a lot more issues than expected. Kate will look into it urgently as it is central for both 2.2.0~beta2, 2.1.6 and the [future changes to opam-repository](https://github.com/ocaml/opam-repository/issues/23789).

### new PRs

- [#5879](https://github.com/ocaml/opam/pull/5879) **(support avoid-version with 0install)** needs someone to have a look at the linked PR in opam-0install again. This is not urgent and can be done later.
- [#5883](https://github.com/ocaml/opam/pull/5883) **(UI improvement for Windows)** At least part of this PR would be nice to have for opam 2.2, as extraction of tarballs is slower on Windows and showing what is happening would make so that users do not wonder if opam crashed every 5 seconds. This was added to list of things to do before the 2.2.0~rc1.

### Misc

Raja wondered if we should enforce a code indentation to avoid unrelated diffs in external contributors' PRs and make the indentation more coherent for ourselves. She opened [#5889](https://github.com/ocaml/opam/issues/5889) to track that.
She also wondered if the `OpamClient` module should be split at some point since that module is particularly big and contains different sections that could be separated. She opened [#5890](https://github.com/ocaml/opam/issues/5890) to track that.

## 2024-03-11

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), David ([@dra27](https://github.com/dra27)), Alpha ([@moyodiallo](https://github.com/moyodiallo))

### opam 2.2

- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** is pretty much ready. David and Raja want to move the definitions to OpamEnv before merging. Kate will do it.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** David is actively working on it.
- [#5840](https://github.com/ocaml/opam/pull/5840) **('+' in package names clashes with opam syntax)** is good to go for David. Raja would like to review it before merge.
- [#5861](https://github.com/ocaml/opam/issues/5861) **(unicode characters makes dune&opam fail)** the release of dune 3.14.1 is on its way and should happen some time this week.
- Cygwin 3.5.2 **(release of cygwin fixing the regressions making it impossible to compile OCaml)** Kate sent an email to the Cygwin maintainers to ask when they think the next release of Cygwin would be, but realized too late it should have been sent instead to the mailing-list. She'll send an email to the mailing-list promptly.
- [#5061](https://github.com/ocaml/opam/issues/5061) **(git source --dev changed to use --depth=1)** Alpha had a chat with Kate last week asking for tasks to do that could help learn about the opam codebase. Kate looked around in tasks to do before the RC and [#5061](https://github.com/ocaml/opam/issues/5061) seemed like an easy enough task which also happens to be reasonably deep inside the codebase to help learn it. Alpha agreed, assigned himself the issue and started working on it. Kate and Raja emphasized that any questions or requests are most welcome.

Modulo Dune 3.14.1 and Cygwin 3.5.2 everything seems to be mostly ready for `2.2.0~beta2` so we anticipate a release soon. Kate wondered if we should start planning for beta3, but after reflection it seems slightly too early for that. David wondered if the release should be the first one to get rid of opam-repository-mingw. Instead we could point to the branch on which the PR adding the compilers support for Windows to opam-repository is, to make sure the PR is usable for everyone and that we are not missing anything, in hope to avoid as little changes as possible for the compiler packages (which would sadly require a rebuild for everyone, even if you're not using Windows)

### new issues

- [#5875](https://github.com/ocaml/opam/issues/5875) **(bad gateway on opam.ocaml.org over the weekend)** this issue has been fixed by the ocaml.org team over the weekend. Kate opened [#5876](https://github.com/ocaml/opam/pull/5876) to make sure people know where to send bugreports next time there is an issue on the website.
- [#5872](https://github.com/ocaml/opam/issues/5872) **(having ocamlopt in /usr/bin breaks when installing a bytecode-only compiler)** Kate and Arthur talked about it previously. It is mostly a build-system specific issue, however Kate wondered if a warning could be issued by opam if it detects ocamlopt in PATH but only ocamlc in the switch. Raja pointed out that this would be against the idea of opam being OCaml agnostic.
- [#5873](https://github.com/ocaml/opam/issues/5873) **(Failure trying to install OCaml 4.11 on Windows)** Kate asked David if the plan for the compiler includes 4.11 and the answer was yes but later. David answered to the ticket.
- [#5874](https://github.com/ocaml/opam/issues/5874) **(should opam deprecate use of git://)** Raja made the case for showing a warning during lint check. Kate argued that git:// are still used by smaller git servers and work just fine. David pointed out that we could simply test if the `dev-repo` is available by simply cloning it when using `opam lint --check-upstream`. That idea made consensus.

### new PRs

- [#5870](https://github.com/ocaml/opam/pull/5870) **(opam 2.1.6)** The proposed changes look good. However we should give a little more time for the change to use git apply to be more wildly tested. It was proposed to wait one week after the release of 2.2.0~beta2 to release 2.1.6. That idea made consensus.
- [#5877](https://github.com/ocaml/opam/pull/5877) **(speedup opam using domainslib)** The proposed changes look good and are very welcome. Kate would like to double-check the 40% speedup claim as she got bitten in the past when benchmarking opam built with 4.14 and 5.0 in [#5518](https://github.com/ocaml/opam/pull/5518). Since most of the PR consists of passing and adding `~task_pool` parameters, Raja wondered if instead the thread pool could be moved as part of `OpamStateConfig`'s global variable. This way the amount of change to the API would be reduced by quite a lot. Kate wondered by how much the changes to dose3 speeds up opam. Kate would also like for someone more familiar with multicore-ocaml to review this work when it's ready.

### Misc

Kate and Raja continued last week's discussion after the meeting about [#5857](https://github.com/ocaml/opam/issues/5857) **(wishlist for opam lock)**. We discussed about introducing the list of repositories as a field in lock files. One of the problems with that is that https repositories do not currently have a set state contrary to git. We wondered if we could use the `stamp: "<hash>"` field from opam.ocaml.org in combination with the `upstream` field to recreate the source git repository at a set commit, that would fix the issue for opam.ocaml.org at the very least and for everyone else they would need to add this field or switch to a git repository, which sounds reasonable.

One other issue is that installing several locked packages would end up with a proliferation of repository and make opam update very slow. We wondered if we could leverage git. If we clone the source repository, all of its git commits should be available, so opam could call `git show <revision>:path/to/opam` and get the state of the packages at a given revision and make them an opam pin when installing the locked package whose value would be the opam file at said hash. However there needs to be a way in the pinned package to retrace the source of the package for `opam lock` to be reproducible.

Use of a future `revision` field has been discussed too, however it would not be useful in this context because there would be no programmatic enforcement of the use of revisions when modifying a package in an opam-repository.

The opam switch export format could be a place of experiment and test a new `repositories` field as the current lock file format reuses the full opam file format and it's harder to change.

Overall we agreed that opam lock is not strictly reproducible, it would need to store the list of the current repositories at their current hashes for that to be the case. We explored the several possibilities to perform that using a new format for opam lock in the future.

## 2024-03-04

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Leandro ([@leostera](https://github.com/leostera)), Ambre ([@ElectreAAS](https://github.com/ElectreAAS)), David ([@dra27](https://github.com/dra27))

### opam 2.2

- [#5683](https://github.com/ocaml/opam/issues/5683) **(MSYS2 support)** was tested by Kate and merged right away.
- [#5741](https://github.com/ocaml/opam/issues/5741) & [#5648](https://github.com/ocaml/opam/issues/5648) **(tar.gz repos support)** Kate hasn't had time to work on it this week again. Was moved to to before the RC.
- [#5802](https://github.com/ocaml/opam/pull/5802) **(fix fish integration)** Ambre split the original PR into several ones [#5864](https://github.com/ocaml/opam/pull/5864) was reviewed right away
- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** David said this is ready to be reviewed and just need to update the tests. Was undrafted and marked for review.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** David says the code is missing some parts. We'll discuss it again next meeting.
- [#5834](https://github.com/ocaml/opam/issues/5834) **(pass extra packages to cygwin's setup.exe)** was moved to do before the RC
- [#5835](https://github.com/ocaml/opam/issues/5835) **(Git-for-Windows warning displayed several times)** was moved to do before the RC
- [#5400](https://github.com/ocaml/opam/pull/5400) **(patch --> git apply)** David reviewed it and it was marked as ready to be merged.
- [#5840](https://github.com/ocaml/opam/pull/5840) **('+' in package names clashes with opam syntax)** The idea was presented to David who was onboard with the idea.
- [#5862](https://github.com/ocaml/opam/pull/5862) **(rm deprecated function SHGetFolderPath on Windows)** David reviewed it and it was marked as ready to merge.
- [#5861](https://github.com/ocaml/opam/issues/5861) **(unicode characters makes dune&opam fail)** Kate spent half of last week debug 3 different critical bugs in Cygwin and Dune/Spawn ([ocaml/dune#10180](https://github.com/ocaml/dune/issues/10180) and [cygwin#255561](https://cygwin.com/pipermail/cygwin/2024-February/255561.html)) and one of the output was this PR that gets rid of a deprecated function on Windows. A note was also added in the project to wait for dune 3.14.1 to release opam `2.2.0~beta2` as the number of people with unicode characters in their name is quite a bit higher on Windows and the current version of dune is corrupting some of the Windows internal environment which in turns makes opam fail.

### new issues

- [#5857](https://github.com/ocaml/opam/issues/5857) **(wishlist for opam lock)** a discussion between Kate and Raja was started at the end of the meeting on the meaning/goals of lock files, however we didn't have enough time to arrive at a conclusion. The discussion will restart at the next meeting.
- [#5859](https://github.com/ocaml/opam/issues/5859) **(make lib-pkg fails)** the lib-pkg target isn't being used and is broken. Kate made a case for [#5494](https://github.com/ocaml/opam/pull/5494) (the fix, removing the *-pkg targets) to be merged before the RC, David agreed.
- [#5860](https://github.com/ocaml/opam/issues/5860) **(melange specific flag/depopt)** Kate had already answered. David pointed out that with the depopt solution, the variable isn't necessary anymore.
- [#5863](https://github.com/ocaml/opam/issues/5863) **(failure when using the temporary opam-repository for windows)** David replied.

### new PRs

- [#5858](https://github.com/ocaml/opam/pull/5858) **(improve CONTRIBUTING.md)** is an idea from Leandro to make it simpler for new or external contributors to contribute to the opam codebase. Raja did a review, Kate will look at it and try to improve it further.
- [#5865](https://github.com/ocaml/opam/pull/5865) **(don't silence errors in shell init scripts)** Kate isn't sure we want that. For example if a syntax gets deprecated, every prompt would output a warning. The PR was left open to leave more time to think about it.

## 2024-02-26

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2

- [#5683](https://github.com/ocaml/opam/issues/5683) **(MSYS2 support)**: Raja hasn't had time to work on it this week.
- [#5741](https://github.com/ocaml/opam/issues/5741) & [#5648](https://github.com/ocaml/opam/issues/5648) **(tar.gz repos support)** Kate hasn't had time to work on it this week again. The WIP branch was shown and the changes needed and TODOs were exposed. Kate should have time to work on it in a couple weeks again so this might have to be moved to beta3.
- [#5802](https://github.com/ocaml/opam/pull/5802) **(fix fish integration)** Raja reviewed it, added some tests and discovered more bugs with fish.
- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** Raja will ask David what to do about this. This is required for beta2.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** Raja will ask David what to do about this. This is required for beta2.
- [#5834](https://github.com/ocaml/opam/issues/5834) **(pass extra packages to cygwin's setup.exe)** might be moved to beta3
- [#5835](https://github.com/ocaml/opam/issues/5835) **(Git-for-Windows warning displayed several times)** might be moved to beta3
- [#5400](https://github.com/ocaml/opam/pull/5400) **(patch --> git apply)** was discussed at the [future of opam-repository meeting](https://discuss.ocaml.org/t/discussions-on-the-future-of-the-opam-repository/13898) and it is needed as soon as possible in 2.1.6 and beta2 so that as much possible as possible get it and do not get an error if packages get removed from opam-repository. Looks good for Raja but would like David to give a review.
- [#5061](https://github.com/ocaml/opam/issues/5061) **(opam source --dev uses shallow clone)** is actually a 2.2 regression and was moved to be done before the RC. There might also be an issue with caching – where the repositories might not be cached at all – that we need to check.
- [#5840](https://github.com/ocaml/opam/pull/5840) **('+' in package names clashes with opam syntax)** Kate had an idea to get filters working. She exposed it to Raja who agreed it might be one of the only solution. Kate hopes to expose it to David next week.

### new issues

- [#5851](https://github.com/ocaml/opam/issues/5851) **(ideas to improve the documentation around repositories)** the documentation isn't clear on what is optional for a repository to be a repository and could be improved.
- [#5853](https://github.com/ocaml/opam/issues/5853) **(shadowing uname breaks opam)** while opam could create a custom C stub to use `uname(2)` (such as in [#4274](https://github.com/ocaml/opam/pull/4274)) to fix this specific errors with uname, this wouldn't be the only breakage in such an environment and we expect users to provide a consistent environment via PATH. Kate will reply to them and close the issue.
- [#5854](https://github.com/ocaml/opam/issues/5854) **(fish is broken on windows)** is one of the issue previously discussed while reviewing [#5802](https://github.com/ocaml/opam/pull/5802)
- [#5855](https://github.com/ocaml/opam/issues/5855) **(autopin should have ?with_version)** is a hole in the API that Kate discovered while working on [opam-build](https://github.com/kit-ty-kate/opam-build). She isn't using autopin anymore and went the more lower-level way instead using `OpamSwitchState.update_pin` and `OpamSwitchAction.write_selections` which seems to be much faster and what she wanted anyway.
- [#5856](https://github.com/ocaml/opam/issues/5856) **(make cold does not honour -j)** -j without argument is used by default and it might be better to use the equivalent of `-j$(nproc)` to avoid stressing smaller machines too much. However for the issue at hand of not honouring `-j` given in argument this should probably be done before the release of 2.2 as more people might use `make cold` to build opam themselves on Windows. This was slotted to do before 2.2.0~rc.

## 2024-02-19

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Raja ([@rjbou](https://github.com/rjbou)), Leandro ([@leostera](https://github.com/leostera))

### opam 2.2

- [#5683](https://github.com/ocaml/opam/issues/5683) **(MSYS2 support)**: Raja opened the PR. Kate tested it briefly and it seemed to work. Kate suggested to detect msys2 automatically when giving e.g. `C:\msys64` and use `<prefix>\usr` instead of simply `<prefix>`. It was also suggested to automatically populate the package manager command option when msys2 is detected. Raja will do the changes.
- [#5741](https://github.com/ocaml/opam/issues/5741) & [#5648](https://github.com/ocaml/opam/issues/5648) **(tar.gz repos support)** Kate hasn't had time to work on it this week again. If this continues the work could be handed over to Raja next week or otherwise moved to a future `2.2.0~beta3`.
- [#5793](https://github.com/ocaml/opam/pull/5793) **(native Windows symlinks)** Kate rewrote it. It needs some testing but it otherwise looks fine. Raja offered to have a look.
- [#5841](https://github.com/ocaml/opam/issues/5841) **(Windows paths appear in Cygwin's .bashrc)** Kate opened the PR, Raja modified to use cygpath and Kate made it use `Lazy`. Kate is wondering if cygpath was doing any transformations that could clash with the single quotes added here. Raja will have a look.
- [#5802](https://github.com/ocaml/opam/pull/5802) **(fix fish integration)** Raja hasn't had time to review it.
- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** is a draft PR by David who isn't there today so we'll talk about it next week.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** is a draft PR by David who isn't there today so we'll talk about it next week.
- [#5834](https://github.com/ocaml/opam/issues/5834) **(pass extra packages to cygwin's setup.exe)** no-one is assigned to it but this is fairly trivial work and will get done when one of us has some spare time.
- [#5835](https://github.com/ocaml/opam/issues/5835) **(Git-for-Windows warning displayed several times)** no-one is assigned to it but this is fairly trivial work and will get done when one of us has some spare time.
- [#5848](https://github.com/ocaml/opam/pull/5848) **(fix handling of git-location in opamrc)** looks good and was reviewed on the spot by Kate. Raja will rebase it and change uses of `init config file` by `opamrc`.

### new issues

- [#2715](https://github.com/ocaml/opam/issues/2715) **(buggy behaviour when disk is full)** a new comment was added and none of us understand how the file descriptors ended up being tangled this way.
- [#5836](https://github.com/ocaml/opam/issues/5836) **(Package variables in depexts)** looks like reasonable feature request to do after 2.2.0.
- [#5838](https://github.com/ocaml/opam/issues/5838) **(env revert not working on Windows)** looks annoying and we'll wait for David's return next week to discuss that again
- [#5839](https://github.com/ocaml/opam/issues/5839) **(cygwin depexts do not fail on missing pkgs)** we might have to parse the output of the package manager. Kate wondered if this also happens if case of failure to download the package or if it's just for missing package. In which case Raja wondered if we could try again to detect all available packages in advance. This was slotted to do before `2.2.0~rc`

### new PRs

- [#5840](https://github.com/ocaml/opam/pull/5840) **(packages with `+` in their name should not have been allowed)** this is a fairly tricky issue brought up by David in [opam-file-format#59](https://github.com/ocaml/opam-file-format/issues/59) in which the `+` character should not have been allowed in the opam syntax as it clashes with the `{pkg1+pkg2:var}` syntax. `+` is forbidden as name in the documentation. Kate wondered if instead we could allow `+` in the name but make the filter syntax parseable somehow. Alpha proposed to use some sort of URL-like formatting. Kate and Raja will try to test what is possible and will report back next week.

## 2024-02-12

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Ambre ([@ElectreAAS](https://github.com/ElectreAAS)), David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))

David won't be available next week and might not be able to make it to the meeting until the 11th of March. Meetings on the 26th and 4th might be moved to accommodate him. TBD.

### opam 2.2

- [#5683](https://github.com/ocaml/opam/issues/5683) **(MSYS2 support)**: Raja hasn't had time to work on it this week. Kate and David proposed to offload to them in a Draft PR as the code is done but only live tests are missing.
- [#5741](https://github.com/ocaml/opam/issues/5741) & [#5648](https://github.com/ocaml/opam/issues/5648) **(tar.gz repos support)** Kate hasn't had time to work on it this week. She was busy with testing the first alpha of OCaml 5.2.
- [#5796](https://github.com/ocaml/opam/pull/5796) **(disable Cygwin ACL)** Kate hasn't had time to apply the review.
- [#5793](https://github.com/ocaml/opam/pull/5793) **(native Windows symlinks)** Kate hasn't had time to apply the review.
- [#5797](https://github.com/ocaml/opam/pull/5797) **(removing env.exe from the list of shells)** was approved by everyone and just needs a rebase. It was then merged.
- [#5794](https://github.com/ocaml/opam/pull/5794) **(don't check for cppo)** was reviewed by Raja and merged.
- [#5804](https://github.com/ocaml/opam/issues/5804) **(Windows paths appear in Cygwin's .bashrc)** nobody was still assigned but there are bigger things to do before beta2 and it looks straightforward to fix.
- [#5755](https://github.com/ocaml/opam/issues/5755) **(weird behaviours of opam tree --test --doc)** Ambre hasn't had time to work on it. She was busy working on Dune.
- David gave an update on the opam-repository work to have ocaml-base-compiler working on Windows and it shouldn't be long before the PR is open. It is confirmed that ocaml-base-compiler will be supporting Windows (some preview version of the fix used ocaml-variants instead) and noted that some `conf-*` packages will have 3 versions instead of 1 due to some windows specific bits (e.g. `g++` has an x86_64 version and a i686 version). This could be improved in the future when cross-compilation is properly supported.

### new issues

- [#5821](https://github.com/ocaml/opam/issues/5821) **(stop magic from happening in OpamFilename)** is from a discussion that happened at the last meeting concerning the internal `OpamFilename` API which we might want to explicitly handle `~/` instead of the opposite currently. This is not slotted for 2.2 at all but we hope to clear this at a future time.
- [#5823](https://github.com/ocaml/opam/issues/5823) **(global last-env)** opam 2.2.0\~alpha introduced the last-env file in each switch in [#5417](https://github.com/ocaml/opam/pull/5417), however when the user removes a switch the last-env file is removed with it, which is an issue. To remedy this last-env would be global instead. Kate was concerned about the proposal to place it in `/tmp` as this directory is writeable and might be a security risk if a package were to write in it. David points out that the content should match the name (checksum) however this is probably md5 so this is still a security risk. This was slotted before 2.2.0\~rc1 as last-env was added in 2.2.
- [#5824](https://github.com/ocaml/opam/issues/5824) **(partial reload on opam update)** opam update already diffs between the preview state and the new one so it would be a big performance improvement to only reload the content of the files that have changed instead of re-reading the repository once again, this is relevant on Windows in particular. While this is not strictly to be done before 2.2.0, this was slotted to do before 2.2.0~rc1 because David pointed out that we should at least show a message indicating that opam is doing something as some users might misunderstand the time this takes to be opam crashing.
- [#5825](https://github.com/ocaml/opam/issues/5825) **(speed-up git+file://)** looks to be a nice feature request for some performance improvement and it doesn't seems to be critical to the 2.2.0 release, so it was tagged as such.
- [#5826](https://github.com/ocaml/opam/issues/5826) **(opam admin add-constraint unwanted edits)** is a straightforward format preservation bug but doesn't make the feature unusable. It is not critical for 2.2.0 so it was left as a feature request to do afterwards.
- [#5827](https://github.com/ocaml/opam/issues/5827) **(opam switch remove instead of rm -rf to remove broken switches)** non-critical feature request.
- [#5833](https://github.com/ocaml/opam/issues/5833) **(run cygwin's setup.exe once)** is a small feature request for a performance improvement on opam init on Windows. This was deemed to be not critical and thus left for a 2.2.x point release.
- [#5834](https://github.com/ocaml/opam/issues/5834) **(pass extra packages to cygwin's setup.exe)** David made a case for this to be added to the `2.2.0~beta2` slot because this would be quite useful to have for setup-ocaml or other CIs and reasonably easy for us to do.
- [#5835](https://github.com/ocaml/opam/issues/5835) **(Git-for-Windows warning displayed several times)** the git-for-windows warning added in the previous `2.2.0~beta1` release shows up several times and should be removed when the user has done what we asked. This was added to the `2.2.0~beta2` slot for now.

### new PRs

- [#5829](https://github.com/ocaml/opam/pull/5829) **(improve and add missing `sys-ocaml-*` variables on Windows)** the `sys-ocaml-*` variables were added a long time ago for the Windows support and are using cygwin shell to parse the output of `ocamlc -config`. However cygwin shell is fairly slow and using cmd instead is much faster. Instead of using a pipe with Cmd it is easier to use `ocamlc -config-var` directly. However this is an OCaml >= 4.08 feature but David points out that older compilers work very poorly on Windows anyway so this is totally fine to do. David also needed the `system` variable for his work on the opam-repository support so it was added there. Kate points-out that the `system` variable before OCaml 5.0 is badly defined and prone to issues, however we might be able to unify the values afterwards in opam for our purpose. Kate also noted that we could add all the config variables directly in the future. This is required for the opam-repository support thus it was slotted for beta2.
- [#5830](https://github.com/ocaml/opam/pull/5830) **(improve cygwin setup.exe)** is a straightforward small tweak to the internal cygwin install. It is not urgent but it is already done so it was slotted to do before `2.2.0~rc1`.
- [#5832](https://github.com/ocaml/opam/pull/5832) **(find a better place for the Cygwin directory in PATH)** opam currently always adds the path to Cygwin at the end of PATH, however some tools in native windows have the same name than their Unix counterpart and cause problems. To remedy this we need to move the cygwin path at the correct place in the PATH so that there are as little problems as possible. This was deemed critical and was slotted to beta2.
- [#5828](https://github.com/ocaml/opam/pull/5828) **(do not let Windows show a windowed dialog on missing dlls)** by default Windows tries to display a dialog box when an error appears such as missing dlls. This stops the execution of the program. To remedy this we disable this dialog on windows as soon as the opam binary starts. The PR was simple enough to be reviewed and merged on the spot.
- [#5831](https://github.com/ocaml/opam/pull/5831) **(recommend developer mode on Windows)** is linked to [#5782](https://github.com/ocaml/opam/issues/5782) and was slotted for beta2.

## 2024-02-05

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Ambre ([@ElectreAAS](https://github.com/ElectreAAS)), Etienne ([@emillon](https://github.com/emillon)), David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))

The meeting ran longer than usual (2 hours)
Raja asked Kate (current note taker) to change the format of the meeting notes to include the title or summary of the issues/PRs to make it easier to read.

### opam 2.2

- [#5683](https://github.com/ocaml/opam/issues/5683) (MSYS2 support) by Raja, is its testing phase
- [#5741](https://github.com/ocaml/opam/issues/5741) & [#5648](https://github.com/ocaml/opam/issues/5648) (tar.gz repos support) by Kate is still in development. It touches a good chunk of the code and will take some more time to finish. Hannes proposed to do the diffing between two tar.gz archives as it is required for conex.
- [#5796](https://github.com/ocaml/opam/pull/5796) (disable Cygwin ACL) by Kate was reviewed by David who would prefer to use pure OCaml instead of Cygwin sed.
- [#5793](https://github.com/ocaml/opam/pull/5793) (native Windows symlinks) by Kate was reviewed by David and both agreed on merging this more-or-less as-is (which means Admin Privileges would be recommended) as a stop-gap and to open a new ticket later to make sure to have a path that does not require Admin Privileges.
- [#5797](https://github.com/ocaml/opam/pull/5797) (removing env.exe from the list of shells) looks good but requires some testing to make sure to understand the issue reported by Jonah about cmdliner. This will be done by Kate.
- [#5794](https://github.com/ocaml/opam/pull/5794) (don't check for cppo) is straightforward and needs a review. Raja is on it.
- [#5804](https://github.com/ocaml/opam/issues/5804) (Windows paths appear in Cygwin's .bashrc) looks straightforward to fix. Nobody was assigned but there are bigger things to do for beta2 before next week's meeting.
- [#5755](https://github.com/ocaml/opam/issues/5755) (weird behaviours of opam tree --test --doc) Ambre is still on it and made progress understanding opam's codebase and test system with help from Kate and Raja.

### new issues

- [#5791](https://github.com/ocaml/opam/issues/5791) (opam env --bare) looks fine and a straightforward feature request for after 2.2.0
- [#5795](https://github.com/ocaml/opam/issues/5795) (why pin-depends does not imply depends) is a fair question and many people fell for it in the past. `pin-depends` are pinned but not installed by default so users can use either in `depends` or `depopts`. Raja suggested that a lint check could be added. Everyone agreed.
- [#5798](https://github.com/ocaml/opam/issues/5798) (no opam repo but sucessful opam init) puzzled Kate and requires more debug. It was tagged as a non-critical bug.
- [#5800](https://github.com/ocaml/opam/issues/5800) (windows installer) we wondered if we should use a batch/powershell script or a windows installer and David suggested that a Powershell script would be much easier to maintain (and is used by Microsoft itself for some it its tools), the rest of the people agreed.
- [#5805](https://github.com/ocaml/opam/issues/5805) (opam admin check --obsolete not working) after the [public meeting for the future of opam-repository](https://discuss.ocaml.org/t/discussions-on-the-future-of-the-opam-repository/13898) the need for a tool to detect packages that aren't required anymore arose and currently this command exists but is way too slow and gives erroneous results.
- [#5806](https://github.com/ocaml/opam/issues/5806) (4.14.1+mscv64c can't link) David has a fix and would like to comment on and close the issue when it's fixed opam-repository/opam-repository-mingw.
- [#5807](https://github.com/ocaml/opam/issues/5807) (broken setup on macOS) is the usual macOS shenanigans but the person who opened the issue doesn't seem to be experienced in environment management to fix this broken setup themselve. Kate started a list of this kind of issues in the [opam doctor feature request](https://github.com/ocaml/opam/issues/601) and will close this issue next time if the person who opened the issue either don't reply or says it's fixed.
- [#5809](https://github.com/ocaml/opam/issues/5809) (VCS pins include untracked files) is indeed a bug to look into bug as it is a 2.1 regression it seems that it is not urgent and can wait until after 2.2.0.
- [#5810](https://github.com/ocaml/opam/issues/5810) (VCS pins use rsync) is a minor issue that we can look into later.
- [#5811](https://github.com/ocaml/opam/issues/5811) (stop support extra-files) is an opam 3.0 type feature request that arose when Kate was coding [#5648](https://github.com/ocaml/opam/issues/5648) as scanning a tar.gz file would be infinitely easier and faster if only 1 file were to be read. David also agreed that is it a problem for opam-repository where duplicated files accumulates. Kate noted that for smaller repositories would could instead have a separate directory that extra-source would target. Raja was concerned that it would make maintenance more complicated but David noted there are ways around it using git for instance.
- [#5814](https://github.com/ocaml/opam/issues/5814) (random recompilation) requires some testing but Kate wondered if the issue could be that Docker rounds up the modification time (see [#3997](https://github.com/ocaml/opam/issues/3997)) in some cases. She asked Louis.
- [#5815](https://github.com/ocaml/opam/issues/5815) (perf regression in opam init --bare) should be straightforward to fix but is not critical.
- [#5816](https://github.com/ocaml/opam/issues/5816) (jobs option not reset when upgrading from 2.1 to 2.2) seems straightforward to fix and everybody agreed doing it regardless of the version number to upgrade to is an ok fix. This was scheduled for 2.2.0 as it is a 2.2 regression.
- [#5817](https://github.com/ocaml/opam/issues/5817) (performance regression when installing lock files) might be related to the recent change in the handling of `--deps-only` and might not be trivial to fix.
- [#5819](https://github.com/ocaml/opam/issues/5819) (should opam init change .profile or .bashrc) Kate pointed out that opam currently doesn't differenciate between POSIX shell and bash and it's a problem as if we were to change the .bashrc it wouldn't be POSIX compatible anymore. Supporting bash separately would be a good idea to understand the problem better. Kate also pointed out that she had to do something extra on top of `opam init` for both login mode and command mode to work with bash when doing the draft for [the official Docker image for OCaml](https://github.com/ocaml-opam/docker-ocaml)

### new PRs

- [#5799](https://github.com/ocaml/opam/pull/5799) (add the list of all repos to opam config report) from Kate is just something that would help debug. Kate wants to list all the repositories explicitly instead of just counting them which is fairly useless for us but this isn't planned for 2.2.0 so this will wait.
- [#5820](https://github.com/ocaml/opam/pull/5820) (support doas in install.sh) is straightforward and was instantly reviewed by Raja.
- [#5818](https://github.com/ocaml/opam/pull/5818) (fix doc of opam lint) is straightforward and was also instantly reviewed by Raja.
- [#5803](https://github.com/ocaml/opam/pull/5803) (handle ~/ in opam init) by Ambre requires a review and the devs are currently unsure what is the best thing to do so it was not slotted for 2.2.0. Then Kate went on tangent about how `OpamFilename.Dir.of_string` shouldn't handle `~/` by default and such thing should be explicit as she went through this code last week and was annoyed by it. However changing this would require thorough checking as this function basically hasn't changed for the past 11 years and is used everywhere in the code, so it's not something we can do immediately so [#5821](https://github.com/ocaml/opam/issues/5821) was opened to remind ourself to look into it in the future.
- [#5802](https://github.com/ocaml/opam/pull/5802) (fix fish integration) by Ambre was slotted for 2.2.0 and just needs a review. Raja is on it.

## 2024-01-29

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Ambre ([@ElectreAAS](https://github.com/ElectreAAS)), Etienne ([@emillon](https://github.com/emillon))

David and Raja could not make it, so the usual core team's "let's organize and see what's left to do and what's new together" has been moved to next week's meeting.

Instead, Ambre asked if she could help with any of the issues, and Kate thought that [#5755](https://github.com/ocaml/opam/issues/5755) being an issue that does not involve Windows [1] but still slotted for the release, would be a great fit to get introduced to the opam internals while helping for the 2.2 release. Ambre was assigned the issue after roughly describing the core issues and possible ways to fix it.

[1]: setting up a Windows machine and learning about the problematic brought by Windows on top of learning about the opam internals would take too long

## 2024-01-22

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), David ([@dra27](https://github.com/dra27)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Ambre ([@ElectreAAS](https://github.com/ElectreAAS))

Side note: Kate was sick last week and still recovering, Raja is sick this week.

### opam 2.2

- 2.2.0~beta1 is released, the blog post is finally up after 8 hours of waiting for [ocaml/infrastructure#92](https://github.com/ocaml/infrastructure/issues/92). Left to do are the Discuss post, ocaml.org changelog and Discord post. Kate is on it.
- For beta2:
  - [#5781](https://github.com/ocaml/opam/issues/5781) & [#5782](https://github.com/ocaml/opam/issues/5782) seem straighforward enough. Kate is on it.
  - [#5741](https://github.com/ocaml/opam/issues/5741): Kate finished up [mirage/ocaml-tar#137](https://github.com/mirage/ocaml-tar/pull/137) so what's left to do is described in https://github.com/ocaml/opam/issues/5648#issuecomment-1883911927. Kate will try to do it but it might take a bit of time.
  - [#5683](https://github.com/ocaml/opam/issues/5683): Raja had done some testing on it previously and this can wait until she comes back.
- David is writting up a proper TODO list for what's left to be done for the compiler packages on Windows. We should have a clearer view next week.

### new issues

- [#5787](https://github.com/ocaml/opam/issues/5787): was discussed among opam dev already. This is planned for the next overall of the opam syntax
- [#5790](https://github.com/ocaml/opam/issues/5790): just a TODO for the release script. Using the -vanilla images might reduce the disk space required. This will require some experementation.

### new PRs

- [#5788](https://github.com/ocaml/opam/pull/5788): Straightforward, looks good.
- [#5789](https://github.com/ocaml/opam/pull/5789): The work is still in progress. Several issues are still to be fixed:
  - Disable unnecessary processes quadrupling the time it takes for the build to finish (Windows Defender, File Indexing, Edge Updater, …)
  - Disable Windows Update for good
  - Windows 10 22H2 removed the possibility to create local accounts on Windows Home, so the installer guide needs to be updated to use Windows Pro instead
  - Re-test again and make sure this is reliable

## 2024-01-15 + 2024-01-17

*Notes to be written down later. Note taker got sick*

## 2024-01-10

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), David ([@dra27](https://github.com/dra27)), Alpha ([@moyodiallo](https://github.com/moyodiallo)), Etienne ([@emillon](https://github.com/emillon))

### opam 2.2

- [#5715](https://github.com/ocaml/opam/pull/5715): David wants to do a last minute change (creating a new function in `OpamConsole` meant for outputs to a pipe instead of to the console would be a better API than adding an optional argument to `OpamConsole.msg`) and it should be ready to merge tonight
- [#5743](https://github.com/ocaml/opam/pull/5743): CI is green and it should be ready to go once rebased above master once [#5715](https://github.com/ocaml/opam/pull/5715) is merge
- [#5718](https://github.com/ocaml/opam/pull/5718): Kate still needs to rename the rest of the internal names for this new `git-location` field (previously named `gitbinfield`/`gitbinpath`/`gitbin` internally and externally) and it should be good to go once this is done, rebased and CI is fixed. Kate chose the new name in the absence of a consensus
- [#5783](https://github.com/ocaml/opam/issues/5783): this issue while not critical per say for the release, might require some non-trivial work to get it done like renaming of the cygwin focused options towards a more future proof approach (e.g. `--win32-distribution-location` instead of `--cygwin-location`). This needs more scrutiny so we’ve slotted it to beta2 in the meantime. We leave it to the next meeting on Monday to decide if this is needed for beta1 or for beta2
- [#5641](https://github.com/ocaml/opam/issues/5641): this issue while not critical per say for the release, might require some non-trivial internal work to get it fixed (see [#5713](https://github.com/ocaml/opam/issues/5713)) and does not seem suited for a point release. So we’ve moved it to be done in beta2 as well

Ran out of time to talk about new issues/PRs

## 2024-01-02

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### opam 2.2

- [#5743](https://github.com/ocaml/opam/pull/5743) is still queued on [#5715](https://github.com/ocaml/opam/pull/5715)
- [#5715](https://github.com/ocaml/opam/pull/5715) needs to be remade using `dup(2)` instead of `threads`
- [#5718](https://github.com/ocaml/opam/pull/5718) should be good to go once the minor typos have been fixed. We mostly disagree with [David's review](https://github.com/ocaml/opam/pull/5718#pullrequestreview-1794191249) as Cygwin bin path is always prepended so displaying a warning would not be fixable for the user
- [#5683](https://github.com/ocaml/opam/issues/5683) is being worked on by Raja
- [#5680](https://github.com/ocaml/opam/pull/5680)'s tests are too complicated to all implement. A minimum specification could be to just check that the MinGW binary is static. Kate is on it.

### new issues

- [#5770](https://github.com/ocaml/opam/issues/5770) is a bug in opam 2.1.5 requiring to do a new 2.1.6 release and a bug in master as well.
- [#5771](https://github.com/ocaml/opam/issues/5771) is a bug on a not officially supported platform and fixing it properly will take time. This is slotted for 2.2.1 for now. In the meantime we have several workarounds that we can try.
- [#5772](https://github.com/ocaml/opam/issues/5772) is a minor bug. We’ll fix it when we have time.
- [#5773](https://github.com/ocaml/opam/issues/5773) looks fixed with master.
