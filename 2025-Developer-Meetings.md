**Next meeting: 15/12/2025 13:00 CET**

*Agenda*:
* look at new issues/PRs (ordered by ["Last updated"](https://github.com/ocaml/opam/issues?q=is%3Aopen%20sort%3Aupdated-desc)) in:
  * opam
  * opam-file-format
  * github.com/ocaml-opam/*
* discuss plans for a public meeting
* discuss how to handle the `next`/`3.0` branch
* triage old issues/PRs in the above listed repositories

## 2025-12-22

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

* [#5283](https://github.com/ocaml/opam/issues/5283) - [#6836](https://github.com/ocaml/opam/issues/6836) - **Add argument --ignore-available-on to ignore availibility of specific packages**:
  * Raja to review
* [#6812](https://github.com/ocaml/opam/issues/6812) - **Set environment variables needed for bash, zsh completion in opam env**:
  * Kate & raja to review
  * There is a consensus on there is no security issue added by adding completion, regarding what opam permit to do today
  * Kate wants to check further what are done with fpath & datadir
* [#6837](https://github.com/ocaml/opam/issues/6837) [#6838](https://github.com/ocaml/opam/issues/6838) - **Speedup pinning local git packages by avoiding the git transport protocol**:
  * Failing test to investigate, to determine if it originates from the cache or from the changes (e.g. permissions)
* [#6839](https://github.com/ocaml/opam/issues/6839) - **Fix switch & repo format upgrade**:
  * Main comment updated with related PRs
  * Merged in session
* [opam-publish#197](https://github.com/ocaml-opam/opam-publish/issues/197) - **Opam publish to my local opam-repository**:
  * We should add some cram tests using local repository when issue resolved
* [opam-publish#186](https://github.com/ocaml-opam/opam-publish/issues/186) - [opam-publish#190](https://github.com/ocaml-opam/opam-publish/issues/190) - **Write the user token only once**:
  * [comment#190](https://github.com/ocaml-opam/opam-publish/pull/190#issuecomment-3689377035)
* [dune#13004](https://github.com/ocaml/dune/issues/13004#issuecomment-3676860941) - **don't write rule db and digest caches when building with -p**:
  * [comment#13004](https://github.com/ocaml/dune/issues/13004#issuecomment-3689477597)

## 2025-12-15

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

* [#6832](https://github.com/ocaml/opam/issues/6832) - **GHA: Regenerate the cache when OPAM_TEST_REPO_SHA is changed**:
  * Raja to review
* [#6833](https://github.com/ocaml/opam/issues/6833) - **opam pin add doesn't upgrade local git repository when the package was already pinned on the same location**:
  * to dig on
* [#5283](https://github.com/ocaml/opam/issues/5283) - **--ignore-constraints-on doesn't ignore package available constraints**:
  * [comment#5283](https://github.com/ocaml/opam/issues/5283#issuecomment-36555941915283)
* lock issue on windows seen on [#6393](https://github.com/ocaml/opam/issues/6393):
  * PR to open, the fix is adding the global lock file into the global state record

## 2025-12-08

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

* [#6824](https://github.com/ocaml/opam/issues/6824) - **builtin-0install: Avoid removing or downgrading packages on upgrades**:
  * It's a good to have
* [#6253](https://github.com/ocaml/opam/issues/6821)/[#6251](https://github.com/ocaml/opam/issues/6827) - **Descr & url handling**:
  * Kate & Raja discussed it last week
  * Raja to open an issue
  * Kate opened a PR
* [#6812](https://github.com/ocaml/opam/issues/6812) - **Set environment variables needed for bash, zsh completion in opam env**:
  * There is no strong consensus about a security breach, especially that it is already possible to shadow an already present binary with an opam install.
* [#6828](https://github.com/ocaml/opam/issues/6828) - **Confusing confirmation behavior when running opam in dumb terminals**:
  * PR [#6829](https://github.com/ocaml/opam/issues/6829) opened by reporter
  * merged during the session
* [#6830](https://github.com/ocaml/opam/issues/6830) - **Simplify the user input method by avoiding termio**:
  * Seems a good idea
  * Kate to update
* [#6826](https://github.com/ocaml/opam/issues/6826) - **Avoid downgrading root packages as much as possible when using the builtin-0install solver**:
  * It's a good to have, all agreed
* [#6831](https://github.com/ocaml/opam/issues/6831) - **Mitigate DNF explosion for depends field with disjoint disjunctions**:
  * Kate to review

## 2025-12-01

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6814](https://github.com/ocaml/opam/issues/6814) - **opam init: fail gracefully when several config files are incorrect**:
  * [comment#6814](https://github.com/ocaml/opam/issues/6814#issuecomment-3607080054)
* [#6625](https://github.com/ocaml/opam/issues/6625) - **Improve performance of opam update/init by changing the structure of the internal http opam repositories (use the tar.gz as-is)**:
  * Raja to look at replies on PR, kate ongoing work
  * [comment#6625](https://github.com/ocaml/opam/issues/6814#issuecomment-3607080054)
* [#6816](https://github.com/ocaml/opam/issues/6816) - **Warn when creating switched without a default repository**:
  * [comment#6816](https://github.com/ocaml/opam/issues/6816#issuecomment-3607225731)
* [#6393](https://github.com/ocaml/opam/issues/6393) - **Internal repos-config new syntax**:
  * [comment#6393](https://github.com/ocaml/opam/pull/6393#issuecomment-3607243913)
  * Raja will prepare a branch for David to look into the issue
  * Raja will push the remaining error fix
* [#6818](https://github.com/ocaml/opam/issues/6818) - **opam show: Reduce I/O when multiple versions of a package exist**:
  * [comment#6818](https://github.com/ocaml/opam/pull/6818#discussion_r2585441274)
* [#6821](https://github.com/ocaml/opam/issues/6821) - **Update the changelog, GHA and documentation after the release of opam 2.5.0**:
  * Approved during the session
  * [comment#6821](https://github.com/ocaml/opam/pull/6821#issuecomment-3607264584)
* [#6820](https://github.com/ocaml/opam/issues/6820) - **Sandboxing is not working on your platform neon**:
  * Kate is on it
* [#6815](https://github.com/ocaml/opam/issues/6815) - **opam env_hook is too agressive, and makes the default install configuration of opam behave invasively in the shell environment**:
  * David will reply
* [#6812](https://github.com/ocaml/opam/issues/6812) - **Set environment variables needed for bash, zsh completion in opam env**:
  * PR to review
  * Kate highlighted a possible security issue, will ask Hannes a Reynir to be sure [comment#6812](https://github.com/ocaml/opam/pull/6812#issuecomment-3597692781)
* [opam-publish#190](https://github.com/ocaml-opam/opam-publish/pull/190) - **Write the user token only once**:
  * Long time issue, Raja to review
* [opam-publish#189](https://github.com/ocaml-opam/opam-publish/issues/189) - **Add support for cmdliner 2.0.0**:
  * [comment#189](https://github.com/ocaml-opam/opam-publish/issues/189#issuecomment-3607370195)

### Other discussions
* `opam-user-setup`:
  * the project was quite abandoned, some update are needed
* Release:
  * Kate proposed to bump ocaml to 5.5 for `make cold`, we'll have some performance enhancement especially for release binaries (not a lot of users launch `make cold`)

## 2025-11-24

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6427](https://github.com/ocaml/opam/issues/6427) - **Should $(opam env) or .opam/opam-init/* setup paths for shell completion scripts ?**:
  * Something good to have
* [#6489](https://github.com/ocaml/opam/issues/6489) - **Do depexts status check at opam update time**:
  * Check with Artemiy if there is something to update
* [#6801](https://github.com/ocaml/opam/issues/6801) - **Support for version inside extra-source?**:
  * [comment#6801](https://github.com/ocaml/opam/issues/6801#issuecomment-3571060361)
* [#6455](https://github.com/ocaml/opam/issues/6455) - **opam init should clear environment variables from previous nuked opam roots**:
  * [comment#6455](https://github.com/ocaml/opam/issues/6455#issuecomment-3576422689)
* [#6803](https://github.com/ocaml/opam/issues/6803) - **shell/build-putenv.ml fails on MSYS2**:
  * [comment#6803](https://github.com/ocaml/opam/issues/6803#issuecomment-3576427533)
* [#6804](https://github.com/ocaml/opam/issues/6804) - **Harden makefile invariants**:
  * Kate to update, then Raja to review
* [#6809](https://github.com/ocaml/opam/issues/6809) & opam2web#250 - **Documentation: Replace the API example by a link to the API** and [opam2web#250](Add links to the API documentation and man-pages ) - **Add links to the API documentation and man-pages**:
  * Raja to review
* [#6810](https://github.com/ocaml/opam/issues/6810) - **GHA: the doc job isn't triggered when doc/Makefile is modified**:
  * [comment#6810](https://github.com/ocaml/opam/issues/6810#issuecomment-3576452571)
* [#6807](https://github.com/ocaml/opam/issues/6807) - **Call man2html only on actual man pages**:
  * Reviewed during meeting
* [#5979](https://github.com/ocaml/opam/issues/5979) - **Display an appropriate error message when the file given to opam init --config does not exist**:
  * Raja to review
* [opam-publish#186](https://github.com/ocaml-opam/opam-publish/pull/186) - **Add 3-attempt limit to get_user_token**:
  * Kate & Raja to review
* [opam-publish#166](https://github.com/ocaml-opam/opam-publish/pull/166) - **Run opam-ci-check lints before submitting a package**:
  * Puneeth to update

### 2.5 release
* No bug reported, final release planned this week

## 2025-11-17

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
#### opam

* [#6793](https://github.com/ocaml/opam/issues/6793) - **reftest: Fix failure when two hashes start with the same two characters**:
  * see [comment#6793](https://github.com/ocaml/opam/pull/6793#issuecomment-3541765718)
* [#6567](https://github.com/ocaml/opam/issues/6567):
  * Artemiy added a big diff, there is no big difference, see [comment#6567](https://github.com/ocaml/opam/pull/6567#issuecomment-3512669492)
  * First Artemiy review & merge \o/
* [#6772](https://github.com/ocaml/opam/issues/6772) - **Update to patch 3.1.0**:
  * Kate to update the PR
* [#6751](https://github.com/ocaml/opam/issues/6751) - **Harden the Makefile's inline shell scripts**:
  * See [comment#6751](https://github.com/ocaml/opam/pull/6751#issuecomment-3546539370)
  * Raja to review
  * retrouver l'article sur les tableau d'exit code
* [#6767](https://github.com/ocaml/opam/issues/6767) - **GHA: Run the main workflows when a change happened in the shell/ directory**:
  * Kate to update the PR
* [#6760](https://github.com/ocaml/opam/issues/6760) - **install.sh: update and fix apparmor section**:
  * Raja to update the PR once [#6767](https://github.com/ocaml/opam/issues/6767) merged_
* [#6797](https://github.com/ocaml/opam/issues/6797) - **opam list --installable: the semantics are not clear in the manpage**:
  * The user is not blocked, it's a pure documentation requirement issue
* [#6777](https://github.com/ocaml/opam/issues/6777)/[#6778](https://github.com/ocaml/opam/issues/6778) - **Documentation on compiler selection**:
  * Kate to update the PR
* [#6489](https://github.com/ocaml/opam/issues/6489) - **Do depexts status check at opam update time**:
  * see [comment#6489](https://github.com/ocaml/opam/pull/6489#issuecomment-3546601372)
* [#6680](https://github.com/ocaml/opam/issues/6680) - **[API] Abstract over repository roots to simplify the addition of new repository formats**:
  * Raja reviewed partially. It'll be reviewed partially once [#6625](https://github.com/ocaml/opam/issues/6625) finished, as it is tied to its use in that PR

#### opam-publish

* [#181](https://github.com/ocaml-opam/opam-publish/pull/181) - **Restore pre-opam-2.5 compatibility**:
  * see [comment#181](https://github.com/ocaml-opam/opam-publish/pull/181#issuecomment-3547209168)
  * approved during meeting
  * opam issue on depends job (origin of the issue) opened [#6798](https://github.com/ocaml/opam/issues/6798)
  * opam issue on cache versioning opened [#6799](https://github.com/ocaml/opam/issues/6799)
* [#179](https://github.com/ocaml-opam/opam-publish/pull/179) - **Automatically migrate user's ssh remotes to https**:
  * Raja to test & review
  * opened an issue about http token error update [#187](https://github.com/ocaml-opam/opam-publish/issues/187)
  * see [comment#179](https://github.com/ocaml-opam/opam-publish/pull/179#issuecomment-3547236530)
* [#184](https://github.com/ocaml-opam/opam-publish/pull/184) - **Advertise the need, and check, for the 'workflow' scope for github personal access tokens**:
  * Kate to update
* More general: add a proper CI to opam-publish, at least to check compilation
  * issue opened [#185](https://github.com/ocaml-opam/opam-publish/issues/185)

### Releases
* No bug reported, 2.5.0#rc1 good to go
* Once [opam-publish#181](https://github.com/ocaml-opam/opam-publish/pull/181) & [opam-publish#179](https://github.com/ocaml-opam/opam-publish/pull/179)

## 2025-11-10

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog

* [#6767](https://github.com/ocaml/opam/issues/6767) (**GHA: Run the main workflows when a change happened in the shell/ directory**):
  * Raja to review
* [#6768](https://github.com/ocaml/opam/issues/6768) (**GHA: Rename the hygiene script for shell/install.sh to install-check**):
  * Approved during meeting
* [#6771](https://github.com/ocaml/opam/issues/6771) (**GHA: Remove the unconditional Windows binary uploads on PRs**):
  * Approved during meeting
* [#6750](https://github.com/ocaml/opam/issues/6750) (**Remove the unused admin scripts**):
  * Raja & David to review
* [#6760](https://github.com/ocaml/opam/issues/6760) (**`install.sh`: update and fix apparmor section**):
  * Queued, Kate to review
* [#6751](https://github.com/ocaml/opam/issues/6751) (**Harden the Makefile's inline shell scripts**):
  * Raja & David to review
* [#6777](https://github.com/ocaml/opam/issues/6777) (**Document how to create a switch with some OCaml compiler configure-time options**):
  * Raja & David to review
* [#6778](https://github.com/ocaml/opam/issues/6778) (**Document how opam chooses the default compiler during opam init and opam switch create**):
  * Raja & David to review
* [#6779](https://github.com/ocaml/opam/issues/6779) (**Allow moving a file to a directory with the same name (and vice-versa) in opam repositories**):
  * PR opened to highlight and add the test, the implementation is to come, not urgent
* [#6567](https://github.com/ocaml/opam/issues/6567) (**Add an even larger real-world diff to benchmark opam update**):
  * Artemiy to review
* [#6736](https://github.com/ocaml/opam/issues/6736) (**old openssl version linked by dream prevents installation of downstream packages**):
  * [comment#6736](https://github.com/ocaml/opam/issues/6736#issuecomment-3512797681)
  * It worth adding a test for file depends, issue opened [#6794](https://github.com/ocaml/opam/issues/6794)
* [#6783](https://github.com/ocaml/opam/issues/6783), [#6782](https://github.com/ocaml/opam/issues/6782) (**First repository update after git package rename uses stale state (version-equivalent packages)**):
  * [comment#6782](https://github.com/ocaml/opam/issues/6782#issuecomment-3512823041)
* [#6772](https://github.com/ocaml/opam/issues/6772) (**Update to patch 3.1.0**):
  * [comment#6772](https://github.com/ocaml/opam/pull/6772#issuecomment-3512866571)
* [#6540](https://github.com/ocaml/opam/issues/6540) (**When doing opam sw create ... --dry-run, avoid creating of the directories**):
  * We integrate the fix as is in 2.5. The more complete PR [##6565](https://github.com/ocaml/opam/issues/#6565) is not yet ready and won't be until 2.5 release, it is bumped to 2.6. Other subsequent PRs are closed ([##6785](https://github.com/ocaml/opam/issues/#6785), [##6788](https://github.com/ocaml/opam/issues/#6788), [##6792](https://github.com/ocaml/opam/issues/#6792)).

### 2.5 release
* We have everything for beta1, entering in release proces

## 2025-11-03

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6680](https://github.com/ocaml/opam/issues/6680) (**[API] Abstract over repository roots to simplify the addition of new repository formats**):
* Raja to review
* [#3830](https://github.com/ocaml/opam/issues/3830) (**opam update patch fails on a file->dir rename in opam repository**):
  * [comment#3830](https://github.com/ocaml/opam/issues/3830#issuecomment-3488227913)
* [#6393](https://github.com/ocaml/opam/issues/6393) (**Internal repos-config new syntax**):
  * Raja will update it
* [#6747](https://github.com/ocaml/opam/issues/6747) (**Bump version to `2.5.0~alpha2~dev`**):
  * closed as irrelevant, we don't use `~dev` in branches
* [#6751](https://github.com/ocaml/opam/issues/6751) (**Harden the Makefile's inline shell scripts**):
  * It needs an update to fix CI [comment#6751](https://github.com/ocaml/opam/pull/6751#issuecomment-3480466731)
* [#6746](https://github.com/ocaml/opam/issues/6746) (**Revert "Update Windows bootstrap dependencies #6592"**):
  * Kate will close this one and open a new PR
* [#6750](https://github.com/ocaml/opam/issues/6750) (**Remove the unused admin scripts**):
  * Kate will update it
* [#4797](https://github.com/ocaml/opam/issues/4797) (**Allow the macOS sandbox to write in the /var/folders/ and /var/db/mds/ directories**):
  * Approved during meeting
* [#6720](https://github.com/ocaml/opam/issues/6720) (**Allow the macOS sandbox to write in the /var/folders/ and /var/db/mds/ directories**):
  * PR to update, Kate and Raja will do another review
* [#6425](https://github.com/ocaml/opam/issues/6425), [#6755](https://github.com/ocaml/opam/issues/6755), [#6756](https://github.com/ocaml/opam/issues/6756), [#6757](https://github.com/ocaml/opam/issues/6757) (**vendoring cmdliner 1.3**):
  * As stated in several comments in the issues/PRs, it is not possible for us to use the environment variable (not complete, not sustainable), ftm, as we want to keep the old mechanism, there is no other option than vendor. This will continue to be discussed.
  * We need to take into account opam-installer, it needs cmdliner too
* [#6758](https://github.com/ocaml/opam/issues/6758) (**build(deps): bump actions/upload-artifact from 4 to 5**):
  * [comment#6758](https://github.com/ocaml/opam/pull/6758#issuecomment-3513302873)
* [#6754](https://github.com/ocaml/opam/issues/6754) (**Syntaxic differences in version numbers are kept accross updates**):
  * Artemiy will take a look
* [#6759](https://github.com/ocaml/opam/issues/6759), [#6761](https://github.com/ocaml/opam/issues/6761) (**./configure --bindir option is not respected**):
  * [comment#6759](https://github.com/ocaml/opam/issues/6759#issuecomment-3513317432)
* [#6760](https://github.com/ocaml/opam/issues/6760) (**install.sh: update and fix apparmor section**):
  * [comment#6760](https://github.com/ocaml/opam/pull/6760#issuecomment-3513399623)
* [#6765](https://github.com/ocaml/opam/issues/6765) (**Fix the placement of the vendored archives in the release tarball**):
  * Raja to review
* [#6764](https://github.com/ocaml/opam/issues/6764) (**installer script: Ensure AppArmor supports the 4.0 abi when dealing with AppArmor**):
  * Approved
* [opam-publish#179](https://github.com/ocaml-opam/opam-publish/pull/179) (**Automatically migrate user's ssh remotes to https**):
  * Kate & Raja to review

 ### 2.5 release
  * It'll be an beta1
  * It'll contain cmdliner vendoring, alpha specific bugs (release with dune, version equivalent & update)
  * if we have time, is should contain macos sandbox fix & build-env one.

## 2025-10-27

*No meeting*

## 2025-10-20

*No meeting*

## 2025-10-13

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2025-10-06

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2025-10-03

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6695](https://github.com/ocaml/opam/issues/6695)/[#6704](https://github.com/ocaml/opam/issues/6704) (**temporary dirs and their cleaning**):
  * We need to be careful to avoid conflicts between 2 opams launced at the same time
  * there is an error in the current code (if & ;), we may not need first PR, but to investigate on removal process as it seems already done
* [#6698](https://github.com/ocaml/opam/issues/6698) (**Use tiny11 to build Windows release binaries instead of Windows 10**):
* [#6711](https://github.com/ocaml/opam/issues/6711) (**GHA re-runs fail during "opam init --no-git-location" with "C:\Program Files\Git\cmd\git.exe fetch -q exited with code 128"**):
  * Windows cache issue, missing `git4windows`, so opam don't find how to call git
* [#6574](https://github.com/ocaml/opam/issues/6574) (**build-env: doesn't seem to be honoured**):
  * the issue is that `setenv` is priotirised over `builenv`
  * [#6713](https://github.com/ocaml/opam/issues/6713) (**Order build-env after setenv**):
    * It would be better to have the code of env vars update & their priorities in one single place
    * We also need to check about precedence for nix variables
* [#6712](https://github.com/ocaml/opam/issues/6712) (**Symlink behaviour under MSys2**):
 * [comment#6712](https://github.com/ocaml/opam/issues/6712#issuecomment-3647600092)
* [#6505](https://github.com/ocaml/opam/issues/6505) (**Fix erroneous recompilations on files with empty but present build/runtest/install/remove field**):
  * Raja to review
* [#6647](https://github.com/ocaml/opam/issues/6647) (**Add AppArmor support to the install script**):
  * Raja tested the PR it is working, but she doesn't know enough apparmor to have an opinion on the permission granularity.
  * We'll try to look up for someone that know beter appaarmor.
* [#6679](https://github.com/ocaml/opam/issues/6679) (**OpamFile.OPAM API: No longer assume that internal opam repositories are directories**):
  * About `opam lint --package`, we could restrain it to pinned packages, but it is a behaviour change (even if not used a lot)
  * About `orig_opam_file` vs `overlay_opam_file`: the change was don because if we remove `lint --package` support, we no longer need to retrieve the origin of the file from repo but only from overlay.
  * We are moving towards a compromise solution: keep the function that permit to access repository files, but to use with care because with tar repository, it will be a time & power consuming operation.
* [#6709](https://github.com/ocaml/opam/issues/6709) (**Add support for the OPAMAUTOANSWER environment variable (for internal use only)**):
  * There is a completeness issue, we need to think about the feature as a whole to avoir iteration with breakage
    * First, we keep/merge that PR with the minimal set that we need to unlock [#6611](https://github.com/ocaml/opam/issues/6611)
    * Then, we conceive the whole feature, adding all confirm name in the map, documentation, etc. to be used by users
* [#6614](https://github.com/ocaml/opam/issues/6614) (**opam update: load only changed opam file**):
  * For extra files, w need to read anyway to have the same behaviour for mismatching files
  * Raja added some tests
  * Raja will update the PR and it should be good to go
  * depends on [#6715](https://github.com/ocaml/opam/issues/6715), ça devrait être bon a mergé
* [opam-publish#175](https://github.com/ocaml-opam/opam-publish/pull/175) (**Use a token to push commits instead of SSH keys**) - [opam-publish#176](https://github.com/ocaml-opam/opam-publish/pull/176) (**Switch from lwt_ssl to tls-lwt**):
  * Tested by KAte, good to go
* [opam-publish#166](https://github.com/ocaml-opam/opam-publish/pull/166) (**Run opam-ci-check lints before submitting a package**):
  * Puneeth to act on it

## 2025-09-22

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#5484](https://github.com/ocaml/opam/issues/5484) (**opam update, Could not update repository "default": Failed to extract archive**):
  * [comment#5484](https://github.com/ocaml/opam/issues/5484#issuecomment-3473862072)
* [#4558](https://github.com/ocaml/opam/issues/4558) (**Opam 2.0.8 doesn't pick new compiler variants when updating a repo**):
  * We need to think about what do we want for repositories default, it remain an open question
* [#6049](https://github.com/ocaml/opam/issues/6049) (**opam layout upgrade from 2.2~alpha to 2.2~beta seems to delete empty switches**):
  * [comment#6049](https://github.com/ocaml/opam/issues/6049#issuecomment-3473863534)
* [#6181](https://github.com/ocaml/opam/issues/6181) (**[Windows] Internal cygwin installation should not populate to the path**):
  * moved to setup ocaml
* [#5967](https://github.com/ocaml/opam/issues/5967) (**Opam windows: ocaml vs ocaml.exe: "Cannot find file topfind"**):
  * Issue in finding `ocamlfind` in Cygwin. Moved to opam repository
* [#6642](https://github.com/ocaml/opam/issues/6642) (**:The archive-mirrors value from repo files are not overridable, displayed nor deduplicated**):
  * [comment#6642](https://github.com/ocaml/opam/issues/6642#issuecomment-3473884337)
* [#6674](https://github.com/ocaml/opam/issues/6674) (**Solver inconsistency between 0install and mccs**):
  * David will take a look
* [#5693](https://github.com/ocaml/opam/issues/5693) (**opam updates a package, then forgets that it did so**):
  * [comment#5693](https://github.com/ocaml/opam/issues/5693#issuecomment-3318705022)
* [#5504](https://github.com/ocaml/opam/issues/5504) (**"resolution of the request timed out" even with OPAMSOLVERTIMEOUT=1200**):
  * Closing [comment#5504](https://github.com/ocaml/opam/issues/5504#issuecomment-3479870685)
* [#5302](https://github.com/ocaml/opam/issues/5302) (**opam switch create fails/passes seemingly at random**):
  * Closing [comment#5302](https://github.com/ocaml/opam/issues/5302#issuecomment-3318731904)
* [#4762](https://github.com/ocaml/opam/issues/4762) (**opam upgrade is confusing when nothing can be upgraded any further because of the current switch invariant**):
  * To dig on
* [#6692](https://github.com/ocaml/opam/issues/6692) (**Pinning a package makes its running its pre-pin removal commands fail**):
  * This is a new pin issue, the new url is fetched instead of the old one. We should be able to retrieve the information from `packages/` to have the good old url, if it wasn't upgraded yet.
  * When installing a package, we could backup old source dir or package to be sure to have the source available somewhere, even if the old url iois no longer reachable.
* [#6440](https://github.com/ocaml/opam/issues/6440)/[#6693](https://github.com/ocaml/opam/issues/6693) (**opam > 2.1 changes the timestamp on source files**):
  * Discussed last week, the issue was opened
* [#6694](https://github.com/ocaml/opam/issues/6694) (**Package builds fail with linking errors**):
  * This should be fixed with 2.4, [comment#6694](https://github.com/ocaml/opam/issues/6694#issuecomment-3318787876)
* [#6697](https://github.com/ocaml/opam/issues/6697) (**Add repository variables update via opam var**):
  * This is a draft PR to test and validatie new syntaxe regarding how we want to use it: adding configuration, variables, etc.
* [#6698](https://github.com/ocaml/opam/issues/6698) (**Use tiny11 to build Windows release binaries instead of Windows 10**):
  * David is not certain about tiny11 usage
* [#6455](https://github.com/ocaml/opam/issues/6455) (**opam init should clear environment variables from previous nuked opam roots**):
* [#6672](https://github.com/ocaml/opam/issues/6672) (**opam remove --force no longer run commands in current directory**):
  * Queued on [reftest-sed-cmd](https://github.com/ocaml/opam/pull/6675), which need some windows debug
* [#6699](https://github.com/ocaml/opam/issues/6699) (**opam source <pkgname> doesn't default to the pinned version of pkgname**):
  * The issue here is that it should take the currently installed or pinned package. To investigate.
* [#6701](https://github.com/ocaml/opam/issues/6701) (**Simplify the src_ext/update-sources.sh script**):
  * David to review
* [#6489](https://github.com/ocaml/opam/issues/6489) (**Do depexts status check at opam update time**):
  * Artemiy to update
* [#6606](https://github.com/ocaml/opam/issues/6606) (**VSCode remote ssh mode isn't detected as interactive mode by our bash shell support**):
  * To dig on
* [#6695](https://github.com/ocaml/opam/issues/6695) (**Clean all created temporary files at exit**):
  * It supports only directories ftm
* [#5896](https://github.com/ocaml/opam/issues/5896) (**Speedup OpamSystem.read by 8%**):
  * We need to check what does re regarding file copy for OCaml 5 compatibility
* [#6665](https://github.com/ocaml/opam/issues/6665) (**opam show displays a source-hash that is not the installed commit**):
  * Already disussed, it is here by design, we may change the behaviour ?
* [#6393](https://github.com/ocaml/opam/issues/6393) (**Internal repos-config new syntax**):
  * Raja to continue todolist
* [#6679](https://github.com/ocaml/opam/issues/6679) (**OpamFile.OPAM API: No longer assume that internal opam repositories are directories**):
  * raja will look at it regarding temp dir cleaning
* [#6614](https://github.com/ocaml/opam/issues/6614) (**opam update: load only changed opam files**):
  * No update to do in the end as we still want it fail at install time if there is extra-files mismatching
* [#6702](https://github.com/ocaml/opam/issues/6702) (**RFC: thinking out loud about signed-by field to accompany git: urls**):
  * Ongoing discussion with hannes, especially regarding connex
* [opam-publish#175](https://github.com/ocaml-opam/opam-publish/pull/175) (**Use a token to push commits instead of SSH keys**):
  * Originates from the need to publish via Github Actions
* [opam2web#247](https://github.com/ocaml-opam/opam2web/pull/247) (**Avoid duplicated archive-mirrors: field in the repo file**):
 * Deduplicate `archive-mirrors`, this can be done stand-alone, opam repo edits anyway their repo file

### Release
* Release of opam-publish 2.6.0 this week

## 2025-09-15

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6679](https://github.com/ocaml/opam/issues/6679) (**OpamFile.OPAM API: No longer assume that internal opam repositories are directories**):
  * It is almost ready but there is an issue with `opam lint --package` that
  changes behaviour as it no longer take the raw file but the processed one
  [comment#6679](https://github.com/ocaml/opam/pull/6679#discussion_r2358616318)
* [#6680](https://github.com/ocaml/opam/issues/6680) (**Abstract opam repository root**):
  * To look at later, it is queued on other PRs
* [#6682](https://github.com/ocaml/opam/issues/6682) (**opam update updates the sources of previously VCS pinned packages**):
  * [comment#6682](https://github.com/ocaml/opam/issues/6682#issuecomment-3457511563)
* [#6683](https://github.com/ocaml/opam/issues/6683) (post-messages should not be displayed on reinstall/upgrades if the message is the same):
  * [comment#6683](https://github.com/ocaml/opam/issues/6683#issuecomment-3457525094)
* [#6684](https://github.com/ocaml/opam/issues/6684) (**GHA: Add OCaml 5.4 and trunk to the test matrix**):
  * [comment#6684](https://github.com/ocaml/opam/pull/6684#issuecomment-3457541592)
* [#6685](https://github.com/ocaml/opam/issues/6685) (**opam lint --check-upstream doesn't check extra-source**):
  * [comment#6685](https://github.com/ocaml/opam/issues/6685#issuecomment-3457547145)
* [#6686](https://github.com/ocaml/opam/issues/6686) (**Re-use already loaded opam files in `OpamRepositoryCommand.update_with_auto_upgrade`**):
  * Noticed on [#6614](https://github.com/ocaml/opam/issues/6614),
  [comment#6686](https://github.com/ocaml/opam/issues/6686#issuecomment-3457558235)
* [#6688](https://github.com/ocaml/opam/issues/6688) (**Add a test showing the behaviour of opam tree on local packages that happen to be already pinned**):
  * Raja will review it
* Since 2.2, untarring once package archives doesn't keep timestamps, which
  * slow down automake jobs. This issue is seen in
  [opam-repository#28495](https://github.com/ocaml/opam-repository/pull/28495)
  ([comment](https://github.com/ocaml/opam-repository/pull/28495#issuecomment-3280007809).
  It could be fixed by [#6440](https://github.com/ocaml/opam/issues/6440) (to
  confirm). An issue [#6693](https://github.com/ocaml/opam/issues/6693) is
  opened.
* [#6659](https://github.com/ocaml/opam/issues/6659) (**Make the computation of pkg:opamfile match its specification**): Raja will review it
* On the alpha release, we plan to release it around the 13th October. The only
  * mandatory PR that needs to be integrated is [#6611 - Fix pinned depends begin
  ignored on simulated pins](https://github.com/ocaml/opam/issues/6611), we can
  split it if depends PRs are blocking it.

## 2025-09-08

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Discussion: change in the dev meeting notes format

Consensus: live note taking by Raja, transcription by Kate. By default, we'll try to put everything in the PRs being discussed and only put a pico-summary (a few words) with a link to those comments or new issues. Everything else can stay in the notes in a "recap format".

### New or newly updated PRs/issues

* [#6659](https://github.com/ocaml/opam/issues/6659) (**Make the computation of `pkg:opamfile` match its specification**):
  * [discussed the origin of the variable and different solutions as the PR in
  its current form would break opam-bin](https://github.com/ocaml/opam/pull/6659#issuecomment-3270665606)
* [#6668](https://github.com/ocaml/opam/issues/6668) (**enrich lock file to contain info about original opam**):
  * [briefly mentioned alternative solution](https://github.com/ocaml/opam/issues/6668#issuecomment-3270686268)
* [#6565](https://github.com/ocaml/opam/issues/6565) (**Enforce dry run not changing opam root**):
  * [discussed what needs to be done to finish this PR](https://github.com/ocaml/opam/pull/6565#issuecomment-3400831004)
* [#6489](https://github.com/ocaml/opam/issues/6489) (**Do depexts status check at opam update time**):
  * Raja will review it in its current state then Kate will review after the
  final rebase
* [#6675](https://github.com/ocaml/opam/issues/6675) (**Reftest: update `sed-cmd`**):
  * [Raja will fix the tricky regexp](https://github.com/ocaml/opam/pull/6675#pullrequestreview-3189633216)
* [#6673](https://github.com/ocaml/opam/issues/6673) (**logging: fix log file management for tests**):
  * Raja wants to do it another way to simplify more of the `OpamSystem` code. We
  should document the behaviour of negative debug level at some point and [move
  the notion of repeatable-debug to a specilised variable](https://github.com/ocaml/opam/issues/6687)
* [#6614](https://github.com/ocaml/opam/issues/6614) (**opam update: load only changed opam files**):
  * [Artemiy will add some benchmarks](https://github.com/ocaml/opam/pull/6614#pullrequestreview-3190203118)
* [#6670](https://github.com/ocaml/opam/issues/6670) (**Add support for OCaml 5.5**):
  * [Kate will improve our CI script to support compiler pre-releases](https://github.com/ocaml/opam/pull/6670#issuecomment-3271013386)
* [#6625](https://github.com/ocaml/opam/issues/6625) (**internal repositories stored as archives and loaded in memory**):
  * [Kate is splitting the new abstraction to a separate PR](https://github.com/ocaml/opam/pull/6625#issuecomment-3270843439)
* [opam-publish#166](https://github.com/ocaml-opam/opam-publish/pull/166):
  * Raja will review it

## 2025-09-01

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

No notes

## 2025-08-25

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

- We went through the 28 new or updated issues and PRs
- No notable discussion that wasn't reported on the tickets

### opam 2.5

No notes

## 2025-08-18

*No meeting*

## 2025-08-11

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))

- We went through the 30 new or updated issues and PRs
- [#6417](https://github.com/ocaml/opam/pull/6417): David will review it when he has time
- [#6633](https://github.com/ocaml/opam/issues/6633): David recalled a similar problem with MSYS2 fixed with a patch to `ocamlfind`. He'll have a look into it when he has time

## 2025-08-04

*No meeting*

## 2025-07-28

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

- We went through the 13 new or updated issues and PRs
- [#6615](https://github.com/ocaml/opam/issues/6615): we discussed several issues with the current behaviour (repository reload when upgrading a patch version, possible breaking out of safe-mode by writing new cache files, …) and concluded that we should at least probably have a variable containing a hash of the current shape of the cache (probably the same string that the `cache-*` files use)
- [#6614](https://github.com/ocaml/opam/pull/6614): we looked at it together and tried to find ways to factorize some of the code which detects the path of opam files but it turned out that the code does very minimal checks regarding the location of the opam files in a repository. The PR in its current file should more or less be ok, but it might be worth to look at repositories structures once again in the future, in a future PR.
- [#6621](https://github.com/ocaml/opam/issues/6621): we were able to reproduce with 2.3 and 2.2 so this isn't a regression
- [#6623](https://github.com/ocaml/opam/issues/6623): on first sight we agreed that these two cases should probably be errors
- [#6489](https://github.com/ocaml/opam/pull/6489): a review was still mistakenly in its draft/pending form
- [#6622](https://github.com/ocaml/opam/issues/6622): we'll look at what happened during the 2.2 release cycle
- [#6596](https://github.com/ocaml/opam/pull/6596): kate tried to debug how opam2web copies html files to the /www directory and did some experiment last week but wasn't able to make staging.opam.ocaml.org to copy the generated html files beyond the already available index.html for both /doc/api and /doc/man.

## 2025-07-21

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

- we went through the 19 new or updated issues and PRs
- [#5824](https://github.com/ocaml/opam/issues/5824): Artemiy has a branch and will open a PR soon
- [#6611](https://github.com/ocaml/opam/pull/6611): this needs more tests before merging and a way to test multiple inputs without using `expect` (either by implementing expect ourselves in the reftest system, or by adding a new environment variable that lists answers to questions/menus like `OPAMANSWERS="pin-and-install=n;try-install-anyway=y" opam install ...`)
- [#6574](https://github.com/ocaml/opam/issues/6574): Kate shared her test-case

### opam 2.4.1

[#6612](https://github.com/ocaml/opam/pull/6612) just needs a review and we should be able to release a quick 2.4.1 in the next couple of days.

## 2025-07-15

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

- [#6596](https://github.com/ocaml/opam/pull/6596): we should remove the previous section and replace it by a link to the API

### opam 2.4

- Modulo one regression fix ([#6598](https://github.com/ocaml/opam/pull/6598)) and an addition to the documentation ([#6407](https://github.com/ocaml/opam/issues/6407)) that we can add during the release, the stable release of opam 2.4 is ready and should start later this week.

### opam 2.5

- Artemiy is looking at [#5824](https://github.com/ocaml/opam/issues/5824) and asked some precisions about it

## 2025-07-07

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))

### New issues/PRs

The issues up to #6589 and PRs up to #6586 didn't require further discussions

### opam 2.4

The rc1 release happened last week as planned, everything went well. Next week should see the stable release if everything goes right.

## 2025-06-30

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6574 and PRs up to #6573 didn't require further discussions

### opam 2.4.0~beta1

The rc1 should be ready by the end the week. Some things are left to do:

* [#6571](https://github.com/ocaml/opam/pull/6571) / [#6563](https://github.com/ocaml/opam/issues/6563): raja
* [#6568](https://github.com/ocaml/opam/pull/6568): kate
* Test benchmark locally [#5896](https://github.com/ocaml/opam/pull/5896): raja
* [#5896](https://github.com/ocaml/opam/pull/5896) / [#6567](https://github.com/ocaml/opam/pull/6567) / [#6561](https://github.com/ocaml/opam/issues/6561): kate
* [#6560](https://github.com/ocaml/opam/issues/6560): kate
* [#6394](https://github.com/ocaml/opam/pull/6394): artemiy. review by raja & kate
* [#6407](https://github.com/ocaml/opam/issues/6407): post rc1

## 2025-06-23

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6564 and PRs up to #6568 didn't require further discussions

* [#6562](https://github.com/ocaml/opam/issues/6562) let's keep it open so that it can be discovered more easily if people encounter this.
* Artemiy discovered an issue with the reftests on macOS where `wc` doesn't have the same output as on Linux, making the `admin.test` reftest fail.

### opam 2.4.0~beta1

We moved the remaining issues unlikely to be fixed before the final release to the 2.5.0~alpha1 milestone and divided the remaining work amongst ourselves:
* [#6407](https://github.com/ocaml/opam/issues/6407) can be done during the rc phase
* [#5896](https://github.com/ocaml/opam/pull/5896): raja will look into the unexpected increase in time taken by `read` that doesn't happen locally
* [#6394](https://github.com/ocaml/opam/pull/6394): artemiy might take over the PR and finish it
* [#6536](https://github.com/ocaml/opam/issues/6536): kate will look into whether or not the ticket was ever a bug or not
* [#6560](https://github.com/ocaml/opam/issues/6560): raja
* [#6561](https://github.com/ocaml/opam/issues/6561) / [#6567](https://github.com/ocaml/opam/pull/6567) / [#6568](https://github.com/ocaml/opam/pull/6568): kate
* [#6563](https://github.com/ocaml/opam/issues/6563): raja

## 2025-06-16

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6548 and PRs up to #6552 didn't require further discussions

* [#6541](https://github.com/ocaml/opam/issues/6541) we don't need more than 8 or 16 anyway since ocaml will not compile any faster

### opam 2.4.0~beta1

TODO:
- Debug GHA: kate
- review [#6544](https://github.com/ocaml/opam/issues/6544): raja
- review [#6520](https://github.com/ocaml/opam/issues/6520): david
- review [#6549](https://github.com/ocaml/opam/issues/6549): kate
- make sure the test in [#6539](https://github.com/ocaml/opam/issues/6539) matches the actual behaviour of opam-repo-ci: raja
  - once done, review it: kate
- review [#6550](https://github.com/ocaml/opam/issues/6550) after the other PRs are merge and this one is rebased: kate
- release: kate

## 2025-06-10

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6536 and PRs up to #6531 didn't require further discussions

- [#6535](https://github.com/ocaml/opam/issues/6535): we need to flip the new switch state field from the overwritten opams to the simulated opams
- [#6528](https://github.com/ocaml/opam/pull/6528), [#6520](https://github.com/ocaml/opam/pull/6520), etc...: sum up of the current statuses of the different experiments. Solution chosen: We merge #6520 in 2.4 and work on a better solution in 2.5.
- [ocurrent/opam-repo-ci#441](https://github.com/ocurrent/opam-repo-ci/issues/441): looked at the issue. It could be an issue with either [#6436](https://github.com/ocaml/opam/pull/6436) or the recent changes to pinned packages. Kate was unable to reproduce locally but we'll try again.

### Discussions

#### `deps-only` behaviour

In order to have the intuitive workflow for users we decided to change the
whole behaviour as described in
[#6520](https://github.com/ocaml/opam/issues/6520) (no self-conflict) and then
take time to do a more fine grained specification for 2.5 (remove only if it is
accurate the removal of installed package).

#### opam 2.4.0~beta1

We're hoping to start the release by the end of the week.
TODO:
- Rebase and merge [#6520](https://github.com/ocaml/opam/pull/6520): Raja
- Open a PR to enable the embedded cygwin setup on Windows in the release script: Kate
- Debug [ocurrent/opam-repo-ci#441](https://github.com/ocurrent/opam-repo-ci/issues/441): Raja
- Test memory usage of large updates (e.g. from [the before-phase1 tag](https://github.com/ocaml/opam-repository/releases/tag/2025-01-before-archiving-phase1)): Kate

## 2025-06-02

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6521 and PRs up to #6523 didn't require further discussions

### Discussions

#### opam 2.4.0~beta1

* [#6513](https://github.com/ocaml/opam/issues/6513): the fix is in `patch`, it has been released and PR will follow to updte external sources patch
* [#6504](https://github.com/ocaml/opam/issues/6504): Kate will finish the PR, then a review
* [#6501](https://github.com/ocaml/opam/issues/6501): deps-only behaviour, we need to test the new behaviour and add some tests

## 2025-05-26

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6521 and PRs up to #6523 didn't require further discussions

### Discussions

#### opam 2.4.0~beta1

We discussed needed PRs for the release, the current plan is : beta1 02/06, rc 09/06, final 16/06

## 2025-05-19

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6514 and PRs up to #6516 didn't require further discussions

### Discussions

#### opam 2.4.0~beta1

Release PRs & issues:
* [#6501](https://github.com/ocaml/opam/issues/6501) : dps-onyl issue, Raja reproduced, she will look at it
* [#6513](https://github.com/ocaml/opam/issues/6513) : stack overflow, guess that it is an issue on `patch`
* [#6498](https://github.com/ocaml/opam/issues/6498) : windows / setup.exe, Raja will give it a try

The current plan is to have the final on 10/06

## 2025-05-12

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6514 and PRs up to #6515 didn't require further discussions

* [#6514](https://github.com/ocaml/opam/issues/6514) (**source cache shouldn't be indexed by the checksum only**) : it is definitively something todo, see [comment](https://github.com/ocaml/opam/issues/6514#issuecomment-2876783449)

## 2025-05-05

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))

### Discussions

Discussed implementation of #6461 **Move the depexts availability calculation at opam update time**

## 2025-04-28

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6491 and PRs up to #6490 didn't require further discussions

### Discussions

#### Windows / MSYS2

There is a view to try to enforce MSYS2 support for 2.5 release.

#### setup.exe

Instead of having setup.exe in cache in opam.ocaml.org, we could add setup.exe
embed in Windows opam binary. It adds only 2M and resolve all network issue
related to that (plus Cygwin website seems to be no more reachable in some
countries). The licensing seems good (GPL).

Related issue: [#6497](https://github.com/ocaml/opam/issues/6497)

#### ocaml-system & switch creation

##### Context

Currently, `ocaml-system` is the compiler installed by default is there is an
ocaml binary on the system. This is very useful to have a quickly set switch,
but with the time there was several issue encountered:
* some system have the compiler installed but not the `compiler-libs`
* some system installs several version of some libraries confusing opam install
  actions

Several proposition were discussed:
* check if the install is consistent and the one needed by opam: it would
  result into too much work to keep synchronised over several distributions.
* remove completely `ocaml-system` from repository, but it is not what is
  wanted: it would break too much process, especially CIs
* remove compiler flag from `ocaml-system`: it would break opam 2.0 users,
  where invariant was not yet introduced
* [#6465](https://github.com/ocaml/opam/issues/6465) (use `default-compiler`
  flag to select invariant): used with other repositories, it would need to
  keep `default-compiler` up-to-date with newly added compilers
* [#6464](https://github.com/ocaml/opam/issues/6464) (remove `eval-variables`
  from invariant computation): it would remove the ability to use
  `eval-variables` for other repositories to compute invariant

We tend for a solution like [#6464](https://github.com/ocaml/opam/issues/6464)
with an option in the global config to re-enable `eval-variables` in invariant
computation. But this won't resolve having `ocaml-system` selected when install
local switchs, or install a switch with the compiler `ocaml` (which ends up as
an invariant).

We finally agreed on a solution of having an `explicit` flag for `ocaml-system`
that would make it installable only if requested explicitly, like that it is
won't be installed by default on switches with an invariant, and won't be
included on computed invariants. It is possible with mccs, we need to check if
it is possible with 0install.

The general behaviour of `explicit` flag would be: the package won't be
installed unless explicitly required via CLI or in the invariant, not if it is
in package dependency.

<!--
ocaml-system:
* having by default : some distro, archlinux mainly
  * there is missing some libraries
  * arch linux -> compiler libs
  * num on macos, you can install different version
  * archlinux: install dune, it installs also the libraries, bc of ocamlfind (system directory avant sitelibs)
  * compiler-lib is another issue
  * macos : num installed, ocamlfind sees it but not opam so it tries to install
* can't check if we have a good install, too much work, we need to check all files for each distro
  * too much work, it is already dirty the way we do it now
  * another point: system compiler are not tested by CI repo, and it is not possible to test the check
* remove ocaml-system
  * break some CIs
  * some compiler users workflows
  * no dev compiler impacted
* remove compiler flag
  * breaks 2.0 users
* 6465: issue is when there is other compilers, you need to remember to add it
* 6466: configuration on opamrc to re enable eval variables
* opam switch create ocaml : not a lot of usages, and people don't end up doing that
* local switches are also impacted: the same way
* proposed solution: have an explicit flag to require its install, you can install ocaml-system only if required explicitely
* confirmation: no more give the ability unless it explicitly requested, via cli, via invariant, not via package dependency
  * remove explicits from guess compiler
* Ask if avoid-version / priority can be added in 0install
* avoid-version -> already here for mccs, not for 0install
-->

## 2025-04-22

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6480 and PRs up to #6476 didn't require further discussions

### Discussions
#### Cygwin `setup.exe` retrieval

Related to issue [#6474](https://github.com/ocaml/opam/issues/6474)

There is more and more Cygwin `setup.exe` issues. Having opam.ocaml.org as a
mirror could help. We end up that we don't want to have a full cygwin mirror on
opam.ocaml.org, but we still can store `setup.exe` and its sha, it is easy to
maintain.

We also need to add a fallback when `setup.exe` fetch fails and there is an
already one present (see [#6495](https://github.com/ocaml/opam/issues/6495))

#### 2.4.0~alpha2

We need to have : [#6448](https://github.com/ocaml/opam/issues/6448) (patch
failures) and
[#6465](https://github.com/ocaml/opam/issues/6465)/[#6466](https://github.com/ocaml/opam/issues/6466)
(no longer have ocaml-system at switch creation b default)

#### ocaml-system & switch creation

related [#6465](https://github.com/ocaml/opam/issues/6465) &
[#6466](https://github.com/ocaml/opam/issues/6466)

After some tests, it is not possible to use the flag `avoid-version` as it is
not working with the solver 0install (it doesn't handles priorities). We need
to find the good way to do it, it seems to be by removing `eval-variables` at
invariant computation, we need more time to validate it or another procedure.

Related issues :
* [#6496](https://github.com/ocaml/opam/issues/6496) : Move eval-variables
  variables from opam default configuration to repository one
* [#6497](https://github.com/ocaml/opam/issues/6497) : Externalise default
  opamrc

## 2025-04-14

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6472 and PRs up to #6469 didn't require further discussions

* [#6465](https://github.com/ocaml/opam/issues/6465),
[#6466](https://github.com/ocaml/opam/issues/6466) (change opam switch creation
compiler default): it is something that can and should be done in the
repository (there is no code in opam that choose `ocaml-system` over
`ocaml-base-compiler`, it's the number of dependencies and solver criteria). We
could use the flag `avoid-version` in order to have the wanted behaviour. We
need to advertise well the change of default behaviour.

### Discussions
#### opam 2.4

We moved issues and PRs that we couldn't take a look in time to the `2.4.0~alpha2` and `2.5.0~alpha1` milestones, and approved the release of `2.4.0~alpha1` tomorrow after the merge of [#5982](https://github.com/ocaml/opam/pull/5982).

## 2025-04-07

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6462 and PRs up to #6450 didn't require further discussions

### Discussions
#### opam 2.4

The release is planned for next week.
We triaged all the tickets and PRs present in the [2.4.0~alpha1 milestone](https://github.com/ocaml/opam/milestone/62), kept the ones we plan to realistically look at or merge, moved the ones that we plan to look at during the alpha/beta phase to the [2.4.0~alpha2 milestone](https://github.com/ocaml/opam/milestone/69), and moved the ones we sadly won't have time to look at, to the [2.5.0~alpha1 milestone](https://github.com/ocaml/opam/milestone/68).

## 2025-03-31

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6445 and PRs up to #6446 didn't require further discussions

### Discussions

#### `cmdliner` ([cmdliner#200](https://github.com/dbuenzli/cmdliner/issues/200))

There is no more need to have 1.3 compatibility as 2.0 will ensure prefixes
usage. We may need to have it more global in our internal cmdliner.

#### `opam list --latest-only` ([#6387](https://github.com/ocaml/opam/issues/6387))

After somme discussion and tests, we want to test a new command that permit to
query using high-level formulae language instead of trying to guess what user
wanted by argument position.

## 2025-03-25

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6430 and PRs up to #6431 didn't require further discussions

### Discussions

#### `cmdliner` ([cmdliner#200](https://github.com/dbuenzli/cmdliner/issues/200))

We continued the discussion about cmdliner fork for opam needs. We can add
cmdliner code in `opam-core` wit only our modification added. The simpler way
to integrate it is to have all cmdliner code in a single module but it will
make backport and updates very painful. Forking cmdliner could add some burden
as it comes automatically with users that may need maintenance over it.
We tend toward having the code in a subdirectory of `opam-core`, making it a
full composant of that library, that is only for  opam lib usage.

#### Shell completion per package

Discussion related to [#6427](https://github.com/ocaml/opam/issues/6427) &
[#3967](https://github.com/ocaml/opam/issues/3967).

Some package may want to add their shell completion script to users shell
session. One big issue is that it can be a potential security issue as it's
shell scripts that are used for completion (even if opam does not check if the
binary is malicious, shell scripts are little more dangerous).

It does not need to be implemented in opam to be tested in the wild, it can be
done by adding environment updates in the packages themselves in opam
repository. This first step will permit us to test how it is used, and how
people use it. It needs to be enforced by a `post-message` that inform user
that shell completion was updated on the system.


## 2025-03-17

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6425 and PRs up to #6422 didn't require further discussions

[#6423](https://github.com/ocaml/opam/issues/6423) (**opam admin add-constraint does not create dependencies**): see [comment](https://github.com/ocaml/opam/issues/6423#issuecomment-2783920933)

[#6425](https://github.com/ocaml/opam/issues/6425) (**cmdliner 2.0.0
support**): We took a tour of ideas for the fork of cmdliner in order to 1.
keep the ability to have prefixes 2. add our proper functions 3. propose to the
community a cmdliner 1.3 without splitting the repository. In order to that we
need to have  proper library for OCaml users that is a cmdliner1 snapshot and
another one that is our own fork that contains opam specific additions (or even
modifications).


## 2025-03-10

Present: Artemiy ([@arozovyk](https://github.com/arozovyk)), David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6413 and PRs up to #6412 didn't require further discussions

- [#6409](https://github.com/ocaml/opam/pull/6409) (Fix opam file lookup when a pin is done with a local directory and a branch is specified): we discussed the proposed change of behaviour of `opam pin ./local-vcs-dir`. It seems that [#4300](https://github.com/ocaml/opam/pull/4300) changed this behaviour in opam 2.1 but it needs further investigations. The proposal would change this behaviour, a warning could be added to notify of the untracked changes in the opam files.

### Discussions

* [#5982](https://github.com/ocaml/opam/pull/5982) (Support Nix depexts with opam env): Tested on an issue and iw working as expected. It reaffirms us on that it is the good way to do it.
* patch: `ocaml-patch.3.0` is merged! Incoming PR.
* The alpha is planned to the beginning of april.

## 2025-03-03

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6405 and PRs up to #6406 didn't require further discussions

### Discussions
#### cmdliner

Issue [#200](https://github.com/dbuenzli/cmdliner/issues/200) on the removal of prefixes in cmdliner.
We use and define opam options having in mind prefixes, having cli versioning too. We want to keep that behaviour, we will see how to: use the environment variable, fork, use internal API, etc.


#### Init default compiler change

PR [#6307](https://github.com/ocaml/opam/pull/6307), see issue [#6407](https://github.com/ocaml/opam/issues/6407)

#### Light & hard upgrades

PR [#6393](https://github.com/ocaml/opam/pull/6393) by default does an hard upgrade. We have the two mechanisms of light and hard upgrade: hard upgrade is a complete lock of opam root to update internal layout, while light upgrade permit to load old opam roots (even if internal files changed) in read only mode, blocking only if a write is needed (by state). This is useful for libraries that uses opam lib and read opam root (e.g. opam-dune-lint), the ones that need to write still need to have the same version for library than binary (e.g. opam-build).
We will try to enforce the rule that no new version of hard upgrade will be defined (last one is `2.0.0~beta5`), only add mechanisms that permit light upgrades.

## 2025-02-24

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6395 and PRs up to #6394 didn't require further discussions

### Discussions

* PR [#6393](https://github.com/ocaml/opam/issues/6393): `repos-config` syntaxe & soft/hard update to discuss on next meeting, we took a tour of parser printer used for the new syntax
* PR [#6394](https://github.com/ocaml/opam/issues/6394) on adding a job that test opam lib reverse dependencies, see [comment](https://github.com/ocaml/opam/pull/6394#issuecomment-2682571344)

## 2025-02-17

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6387 and PRs up to #6381 didn't require further discussions

### Discussions

#### opam list selector precedence

Issue [#6387](https://github.com/ocaml/opam/issues/6387)
See [comment](https://github.com/ocaml/opam/issues/6387#issuecomment-2663192441) and [comment](https://github.com/ocaml/opam/issues/6387#issuecomment-2669449210)

#### `opam install . --deps-only` issue

Issue [#6379](https://github.com/ocaml/opam/issues/6379)/[#6248](https://github.com/ocaml/opam/issues/6248) & PR [#6256](https://github.com/ocaml/opam/issues/6256)
see [comment](https://github.com/ocaml/opam/issues/6248#issuecomment-2669505384) and issue [#6390](https://github.com/ocaml/opam/issues/6390).

## 2025-02-10

Present: David ([@dra27](https://github.com/dra27)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### New issues/PRs

The issues up to #6379 and PRs up to #6377 didn't require further discussions

<!--
https://github.com/dbuenzli/topkg/issues/142#issuecomment-2619545503
https://github.com/ocaml/setup-ocaml/pull/933
-->

### Discussions

#### `opam admin` split

There is no (simple) way to keep a complete working history, and it is not
required for other plugins. The solution we would go for is to just keep the
history and make plugins changes on top of that, like that we have at least a
working `git blame`. Everything is ready for the split, we pause that until we
see more with `opam admin` users.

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
