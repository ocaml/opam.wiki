**Next meeting: 30/11/2026 13:00 CET**

*Agenda*:
* Link: https://meet.jit.si/opam-dev-meeting - **Please let us know before joining**
* look at new issues/PRs (ordered by ["Last updated"](https://github.com/ocaml/opam/issues?q=is%3Aopen%20sort%3Aupdated-desc)) in:
  * opam
  * opam-file-format
  * github.com/ocaml-opam/*
* discuss plans for a public meeting
* discuss how to handle the `next`/`3.0` branch
* triage old issues/PRs in the above listed repositories
* push the latest upstream changes to the [codeberg mirror](https://codeberg.org/ocaml/opam)

## 2026-11-30
Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Nathan ([@NathanReb](https://github.com/NathanReb))

### Backlog
  * [#7252](https://github.com/ocaml/opam/issues/7252) - **Update the vendored cmdliner to 2.1.2 - #7252**:
    * Reviewed in session
  * [#5475](https://github.com/ocaml/opam/issues/5475) - **Failing switch reinstall no more drop switch layout - #5475**:
    * Raja to review Kate proposal
  * [#7215](https://github.com/ocaml/opam/issues/7215) - ****:
    * no consensus, entre permettre une plus fine granularité et un stop tout le temps
    * demander dans le post de release si les gen veulent l'option
  * [#7253](https://github.com/ocaml/opam/issues/7253) - **Fix OpamCompat.List.equal on OCaml 4.11**:
    * Kate to do a `micro_http` release
    * Raja to review
  * [#7246](https://github.com/ocaml/opam/issues/7246) - **Install a package from a given repository**:
    * Nathan to answer
  * [#7178](https://github.com/ocaml/opam/issues/7178) - **Make switch_state a private type**:
    * Raja to answer
  * [#7256](https://github.com/ocaml/opam/issues/7256) - **reftest: remove OPAM environment variable**:
    * [comment#7256](https://github.com/ocaml/opam/issues/7256#issuecomment-7959257422)
  * [#7205](https://github.com/ocaml/opam/issues/7205) - **opam switch create does not create the directory share**:
    * updated, to review
  * [#7263](https://github.com/ocaml/opam/issues/7263) - **No longer track .opam-switch in install job**:
    * Missing a test
  * [#7267](https://github.com/ocaml/opam/issues/7267) - **GHA: Fix the depexts-nix run**:
    * Reviewed in session
  * [#7269](https://github.com/ocaml/opam/issues/7269) - **GHA: Fix macOS runners**:
    * Reviewed in session

## 2026-11-23
Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Pierre ([@Halbaroth](https://github.com/Halbaroth))

Ongoing works discussion

### Backlog
  * [#7232](https://github.com/ocaml/opam/issues/7232) - **Add macOS 27 support to 'make cold' (upgrade OCaml to 4.14.5)**:
    * [comment #72372](https://github.com/ocaml/opam/pull/7232#issuecomment-7170818889)
    * On Linux CI failure, we see at the end of the week if [ocaml/opam-repository#28250](https://github.com/ocaml/opam-repository/issues/28250) is fixed, otherwise we downgrade Ubuntu version to 24
  * [#7247](https://github.com/ocaml/opam/issues/7247) - **Ensure that opam of the dune workspace is always used in reftests**:
    * In the end it is a fix for dune 3.25 that changed the behaviour
    * TODO: rename he commit, the title, update main comment and link the 3.25 dune PR
    * Remove OPAM environment variable, open an issue #7256
  * [#7242](https://github.com/ocaml/opam/issues/7242) - **[2.6 backport] Add cli version 2.6 to the supported list**:
    * Waiting CI fix
  * [#7246](https://github.com/ocaml/opam/issues/7246) - **Install a package from a given repository"<**:
    * Good feature to have, not easy to implement
    * [comment #7346](https://github.com/ocaml/opam/issues/7246#issuecomment-7105748620)
  * [#7248](https://github.com/ocaml/opam/issues/7248) - **Fix the dead aspcud links in the solver documentation**:
    * [comment #7248](https://github.com/ocaml/opam/pull/7248#issuecomment-7104527681)
  * [#7250](https://github.com/ocaml/opam/issues/7250) - **Reinstalling a non-pinned package at the same version can build it from an empty directory**:
    * This is a #6440 regression, Kate will look at it
  * [#7251](https://github.com/ocaml/opam/issues/7251) - **docs: fix doc typos**:
    * Good to go, squash & merge

## 2026-11-16

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Nathan ([@NathanReb](https://github.com/NathanReb)), Pierre ([@Halbaroth](https://github.com/Halbaroth))

Ongoing works discussion

### Backlog
  * [#7229](https://github.com/ocaml/opam/issues/7229) - **Add cli version 2.6 to the supported list**:
    * It is missing the backport PR to 2.6.2
  * [#7230](https://github.com/ocaml/opam/issues/7230) - **Fix misleading message from opam upgrade when the switch is as up-to-date as possible**:
    * On the idea, lgtm, need to polished
    * Raja to review
  * [7232](https://github.com/ocaml/opam/issues/7232)  / [#7233](https://github.com/ocaml/opam/issues/7233) - **Add macOS 27 support to 'make cold' (upgrade OCaml to 4.14.5)**:
    * Good to go
  * [#7231](https://github.com/ocaml/opam/issues/7231) - **opam ugprade upgrades all the dev pins without updating sources**:
    * Needs more discussion, open an issue ?
  * [#7236](https://github.com/ocaml/opam/issues/7236) - **Fix dead links in the documentation**:
    * Rebase & good to go
  * [#7235](https://github.com/ocaml/opam/issues/7235) - **Add documentation about sandboxing rules**:
    * Raja à review
  * [#7241](https://github.com/ocaml/opam/issues/7241) - **builtin-0install: use -changed in the fixup criteria, as other solvers do**:
    * Kate to review

## 2026-11-09

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Nathan ([@NathanReb](https://github.com/NathanReb)), Pierre ([@Halbaroth](https://github.com/Halbaroth))

Ongoing works discussion

## 2026-11-02

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), David ([@dra27](https://github.com/dra27)), Nathan ([@NathanReb](https://github.com/NathanReb))

Ongoing works discussion & IA policy

### Backlog
  * [#6868](https://github.com/ocaml/opam/issues/6868) - **Update argument definitions with cmdliner completion functions**:
    * To close in favor to #6869
    * If we can have some test, it would be neat!
  * [#7221](https://github.com/ocaml/opam/issues/7221) - **opam list --depends-on=X --latests-only should not show packages that do not depend on X in their latest version**:
    * [comment #7221](https://github.com/ocaml/opam/issues/6387#issuecomment-6579467293)
  * [#7226](https://github.com/ocaml/opam/issues/7226) - **SunOS/Illumos support**:
    * [comment #7226](https://github.com/ocaml/opam/pull/7226#issuecomment-7170755895)
  * [#2160](https://github.com/ocaml/opam/issues/2160) - **Solaris 10 patch command doesn't get file to patch** | [#3859](https://github.com/ocaml/opam/issues/3859) - **diff doesn't have -a on Solaris**:
    * [comment #2160](https://github.com/ocaml/opam/issues/2160#issuecomment-7170739174)

## 2026-10-26

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

Ongoing works discussion

### Backlog
  * [#7219](https://github.com/ocaml/opam/issues/7219) - **Do not install pin-depends if they are not required**:
    * Issue #7255 opened
  * [#6604](https://github.com/ocaml/opam/issues/6604) - **Disable the use of bash scripts when sh is detected**:
    * [comment #](https://github.com/ocaml/opam/pull/6604#issuecomment-7170655558)

## 2026-10-19

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7204](https://github.com/ocaml/opam/issues/7204) - **Add opam install --fail-fast**:
    * [comment #7204](https://github.com/ocaml/opam/pull/7204#issuecomment-7170620539)
  * [#7205](https://github.com/ocaml/opam/issues/7205) - **opam switch create does not create the directory share**:
    * [comment 7205#](https://github.com/ocaml/opam/pull/7205#issuecomment-7170606452)
  * [#7210](https://github.com/ocaml/opam/issues/7210) - **Make opamfile deprecated fields a no-op**:
    * [comment 7210#](https://github.com/ocaml/opam/issues/7210#issuecomment-7170593059)
  * [#7214](https://github.com/ocaml/opam/issues/7214) - **Slightly speedup unknown package and unknown version detection when displaying conflict messages**:
    * Raja to review
  * [#7113](https://github.com/ocaml/opam/issues/7113) - **Opam should have opam-audit integrated**:
    * [comment #7113](Slightly speedup unknown package and unknown version detection when displaying conflict messages - #7214)
  * [#7215](https://github.com/ocaml/opam/issues/7215) - **Ask for confirmation before doing any action by default**:
    * [comment #7215](https://github.com/ocaml/opam/pull/7215#issuecomment-7170569061)
  * [#5475](https://github.com/ocaml/opam/issues/5475) - **Failing switch reinstall no more drop switch layout**:
    * Raja to review
  * [#7213](https://github.com/ocaml/opam/issues/7213) - **Fix a bug that caused a missing depext not to be reported properly**:
    * Raja to review

## 2026-10-14

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7183](https://github.com/ocaml/opam/issues/7183) - **External commands experiencing failure should print details of why they failed instead of simply the exit code**:
    * [comment #7183](https://github.com/ocaml/opam/issues/7183#issuecomment-7170523540)
  * [#7188](https://github.com/ocaml/opam/issues/7188) - **Optimise slightly some of the uses of OpamPackage.Map.filter**:
    * Raja to look at the [comment](https://github.com/ocaml/opam/pull/7188#discussion_r4188350598)
  * [#7175](https://github.com/ocaml/opam/issues/7175) - **Optimise OpamSwitchState.filter_available_packages slightly**:
    * Raja to review
  * [#7178](https://github.com/ocaml/opam/issues/7178) - **Make switch_state a private type**:
    * [comment #7178](https://github.com/ocaml/opam/pull/7178#issuecomment-7170545882)
  * [#7192](https://github.com/ocaml/opam/issues/7192) - **opam switch remove: clear links from linked dirs**:
    * [comment #7192](https://github.com/ocaml/opam/issues/7192#issuecomment-7195041081)
  * [#3962](https://github.com/ocaml/opam/issues/3962) - **install.sh don't allow user installation if a system-wide install exists**:
    * Still hitting
  * [#7196](https://github.com/ocaml/opam/issues/7196) - **No longer change timestamps when copying files**:
    * Update main comment to add a test
  * [#7084](https://github.com/ocaml/opam/issues/7084) - **OpamFilename.parse_patch: change labelled argument name and type**:
    * Raja to answer
  * [#7200](https://github.com/ocaml/opam/issues/7200) - **Avoid redundant comparison during opam switch list-available**:
    * Reviewed in session
  * [#7201](https://github.com/ocaml/opam/issues/7201) - **https://opam.ocaml.org/install.sh can not be run unattended**:
    * Documentation needed

## 2026-10-13

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Nathan ([@NathanReb](https://github.com/NathanReb))

### IA.md
  * Discussion about an IA.md and issue/PR templataes

### 2.7 release plans
  * Freeze & release an alpha on 1st december
  * Users can test during december
  * For next releases, we can see the timing depending on last final release

### Meeting notes format
  * There is a consensus to keep it as is : listing of reviewed issues/PRs when there is something relevant to note + a comment in the issue/PR linked below

## 2026-10-05

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7168](https://github.com/ocaml/opam/issues/7168) - **opam pin add <repo> small performance trick**:
    * [comment #7168](https://github.com/ocaml/opam/issues/7168#issuecomment-5998601875)
  * [#7169](https://github.com/ocaml/opam/issues/7169) - **Fix --dry-run on pins - #7169**:
    * [comment #7169](https://github.com/ocaml/opam/pull/7169#issuecomment-5998614908)
  * [#7166](https://github.com/ocaml/opam/issues/7166) - **Install depexts for new packages instead of all packages in solution - #7166**:
    * Raja to review
  * [#7139](https://github.com/ocaml/opam/issues/7139) - **Fail when opam switch show is given a switch that isn't installed - #7139**:
    * the PR is waiting some IA.md document
  * [#7172](https://github.com/ocaml/opam/issues/7172) - **Update the "lockfile" with the latest version of checkseum and decompress - #7172**:
    * reviewed in session
  * [#7175](https://github.com/ocaml/opam/issues/7175) - **Optimise OpamSwitchState.filter_available_packages slightly - #7175#7175**:
    * Raja to review
  * [#7176](https://github.com/ocaml/opam/issues/7176) - **GHA: Remove now unnecessary git config safe.directory from CI**:
    * [comment #7176](https://github.com/ocaml/opam/pull/7176#issuecomment-5999931410)
    * [#7186](https://github.com/ocaml/opam/issues/7186) to discuss opam binaries in CI scripts
    * [#7190](https://github.com/ocaml/opam/issues/7190) to discuss depext jobs reworking
      * Raja highlighted that it was actually done on purpose to take advantage from Docker image caching steps when these scripts are run locally (for testing, their update, or debug)
      * Kate highlighted that CI scripts/jobs shouldn't be made to be run locally, a separate scripts could be crafted for that
      * Raja proposed to have a meta script that is used locally and by CI, each use would add its specific elements (except docker cache, the only diff is mounting point/cloning and working dir, see [script](https://github.com/ocaml/opam/blob/d3b7b4f9d8cef82581258c93303baaf9cfef3b0d/.github/scripts/depexts/generate-actions.sh#L176-L185)
  * [#7177](https://github.com/ocaml/opam/issues/7177) - **GHA Depends-Linux jobs assume that all project follow the same branch/version scheme as opam-rt**:
    * [comment #7177](https://github.com/ocaml/opam/issues/7177#issuecomment-5999487300)
  * [#7178](https://github.com/ocaml/opam/issues/7178) - **Make switch_state a private type**:
    * [comment #7178](https://github.com/ocaml/opam/pull/7178#issuecomment-5999798226)
    * New issue [#7184](https://github.com/ocaml/opam/issues/7184) for switch state abstraction & [#7185](https://github.com/ocaml/opam/issues/7185) for repo state
  * [#7173](https://github.com/ocaml/opam/issues/7173) - **Show git command's output on failure**:
    * Too much changes for 2.6.1, moving to 2.7

## 2026-09-28

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7157](https://github.com/ocaml/opam/issues/7157) - **Deduplicate some depexts related code in OpamSwitchState**:
    * Raja to review
  * [#7154](https://github.com/ocaml/opam/issues/7154) - **Remove unnecessary set operations in OpamSwitchState.universe**:
    * Raja to review
  * [#7160](https://github.com/ocaml/opam/issues/7160) - **Remove the dose3 dependency and use the builtin-0install solver to print conflicts instead**:
    * We want to recreate how the diagnosis is done by Dose3, which is not part of 0install. Once done, we'll need to optimise it.
  * [#7140](https://github.com/ocaml/opam/issues/7140) - **Investigate landlock(7) as a replacement to bubblewrap**:
    * We discussed landlock use. We'll need to write an C binary that is shipped into opam.
    * Discussion #6 opened to discuss sandbox

### Old PRs
  * [#5625](https://github.com/ocaml/opam/issues/5625) - **Line edit About.md**:
    * Set as consider closing, we'll need to update the about
  * [#5641](https://github.com/ocaml/opam/issues/5641) - **Line edits for Manual doc**:
    * Set as consider closing
  * [#5486](https://github.com/ocaml/opam/issues/5486) - **No opam init hook eval when .envrc from direnv**:
    * Is it resolved ? [comment #5486](https://github.com/ocaml/opam/pull/5486#issuecomment-5871561339)
    * Set as consider closing, [comment2 #5486](https://github.com/ocaml/opam/pull/5486#issuecomment-7170453455)
  * [#5981](https://github.com/ocaml/opam/issues/5981) - **Add a "trust cache" repository option**:
    * Closed, issue [#7167](https://github.com/ocaml/opam/issues/7167) opened to track the issue

## 2.6.1
  * Some remaining PRs

## 2026-09-21

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#6963](https://github.com/ocaml/opam/issues/6963) - **opam fails on git ls-files**:
    * It will be in 2.6.1, it can seen as a regression
  * [#7144](https://github.com/ocaml/opam/issues/7144) - **depexts: Add support for brew 6.0.0's interactive mode**:
    * To test
  * [#7145](https://github.com/ocaml/opam/issues/7145) - **Upgrade to cudf 0.11~rc1**:
    * We can vendor the needed part of Dose
    * It remains a part of the solver that is hard to untie. The idea is to switch to 0install functions.
    * Reviewed in session
  * [#7149](https://github.com/ocaml/opam/issues/7149) - **Change in behavior on index.tar.gz with leading slash**:
    * [comment #1749](https://github.com/ocaml/opam/issues/7149#issuecomment-5760555852)
  * [#7151](https://github.com/ocaml/opam/issues/7151) - **Post 2.6.0 release bumps**:
    * It is queued because of [#6963](https://github.com/ocaml/opam/issues/6963) git config failures
  * [#7152](https://github.com/ocaml/opam/issues/7152) - **opam 2.6.0 ignores git system/global config, suggest using envvar**:
    * [comment #7152](https://github.com/ocaml/opam/issues/7152#issuecomment-5760802572)
    * We'll need to add some documentation about `GIT_` variables, no longer hide git errors
  * [#7138](https://github.com/ocaml/opam/issues/7138) - **Add explicit support for Haiku**:
    * Raja to review
  * [#6693](https://github.com/ocaml/opam/issues/6693) - **opam > 2.1 changes the timestamp on source files**:
    * [comment #6693](https://github.com/ocaml/opam/issues/6693#issuecomment-6043178087), PR opened with the fix [#7196](https://github.com/ocaml/opam/pull/7196)
  * [#7153](https://github.com/ocaml/opam/issues/7153) - **opam install --deps-only no longer installs the target package's own depexts**:
    * [comment #7153](https://github.com/ocaml/opam/issues/7153#issuecomment-5760988116)
  * [#7155](https://github.com/ocaml/opam/issues/7155) - **opam init --reinit -i doesn't update ~/.bashrc if it contains alias o='eval $(opam env)'**:
    * [comment #7155](https://github.com/ocaml/opam/issues/7155#issuecomment-5761118355)
  * [opam2web/#263](https://github.com/ocaml-opam/opam2web/pull/263):
    * Reviewed in session

### Old PRs
  * [#3958](https://github.com/ocaml/opam/issues/3958) - **Support etc_root and etcexec_root in opam-installer**:
    * Good to update
  * [#5184](https://github.com/ocaml/opam/issues/5184) - **Add --keep-default-environment flag to admin list**:
    * issue #7254 opeend
  * [#5335](https://github.com/ocaml/opam/issues/5335) - **Improve non UTF8 output - #5335**:
    * Closing
    * [comment #5335](https://github.com/ocaml/opam/pull/5335#issuecomment-5762381062)
  * [#5372](https://github.com/ocaml/opam/issues/5372) - **Check for available packages with homebrew**:
    * Now that we have depexts update at opam update, we can have slow availablitiy polling commands
    * [comment #5372](https://github.com/ocaml/opam/pull/5372#issuecomment-5761629877)
  * [#5449](https://github.com/ocaml/opam/issues/5449) - **Reftests: Clone opam-repository once and use it locally instead of downloading individual commits**:
    * Raja to test
  * [#5475](https://github.com/ocaml/opam/issues/5475) - **Failing switch reinstall no more drop switch layout**:
    * To update

## 2026-09-14

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Nathan ([@NathanReb](https://github.com/NathanReb))

### Release
  * so far so good, schedules this week
  * final release this week

### Backlog
  * [#7113](https://github.com/ocaml/opam/issues/7113) - **Opam should have opam-audit integrated #7113**:
    * Kate: Looking at how CVE notes are calculated, it worth to update opam ones on ocaml advisory databas
  * [#7138](https://github.com/ocaml/opam/issues/7138) - **Add explicit support for Haiku**:
    * Raja to review
    * Depexts for Haiku are in another PR, [#6614](https://github.com/ocaml/opam/issues/6614)

### Discussion
  * Nathan: On the story of switching `installed` switch state set to a map to
  ensure by the type that there is no 2 package name with different version in
  that set. We discussed the structure to use, and its implications.
  * Kate: Removing `extlib` dependency from `cudf`, and after that, try to
  remove `dose3` dependency as we only use some simple functions. The idea is
  to vendor them. It would remove some dependencies for opam, and especially
  unmaintained ones.

## 2026-09-09

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7120](https://github.com/ocaml/opam/issues/7120) - **release: Ensure 32bit binaries have matching architectures**:
    * reviewed in session
  * [#7121](https://github.com/ocaml/opam/issues/7121) - **release: use 'make compiler' instead of duplicating compiler build steps - #7121**:
    * [comment on #7121](https://github.com/ocaml/opam/pull/7121#issuecomment-5682306307)
  * [#7123](https://github.com/ocaml/opam/issues/7123) - **opam install --save**:
    * [comment on #7121](https://github.com/ocaml/opam/issues/7123#issuecomment-5682327304)
  * [#7124](https://github.com/ocaml/opam/issues/7124) - **Speed-up `OpamFile.OPAM.*equal` when the two parameters are strictly equal**:
    * [comment on #7124](https://github.com/ocaml/opam/pull/7124#issuecomment-5682335321)
  * [#7127](https://github.com/ocaml/opam/issues/7127) - **Add an exhaustive test showing the behaviour of the conflicts field**:
    * Raja to review
  * [#6714](https://github.com/ocaml/opam/issues/6714) - [#7128](https://github.com/ocaml/opam/issues/7128) - **OpamProcess.create_process_env: Fix empty argument handling when calling a Cygwin binary**:
    * Kate: add an explanatory comment about the underlying issue
  * [#7132](https://github.com/ocaml/opam/issues/7132) - **Unlisted extra-files from the files/ directory aren't copied to the build directory when installing packages from a 1.2 repository**:
    * [comment on #7132](https://github.com/ocaml/opam/issues/7132#issuecomment-5682343867)
  * [#7133](https://github.com/ocaml/opam/issues/7133) - **reftest: add <pkg: helper that doesn't launch an opam update**:
    * [comment on #7133](https://github.com/ocaml/opam/issues/7132#issuecomment-5682343867)
  * [#7130](https://github.com/ocaml/opam/issues/7130) - **Use stdlib version of Map.update**:
    * Raja to review
  * [#7136](https://github.com/ocaml/opam/issues/7136) - **Upgrade the lockfile to use OCaml5 by default to build opam on 64bit platforms**:
    * [comment on #7136](https://github.com/ocaml/opam/pull/7136#issuecomment-5682351926)

## 2026-08-31

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7105](https://github.com/ocaml/opam/issues/7105) - **Add a new --exclude-sections argument to opam-installer**:
    * [comment #7105](https://github.com/ocaml/opam/issues/7105#issuecomment-5496170595)
  * [#7106](https://github.com/ocaml/opam/issues/7106) - **Stop scanning certain directories twice and attempt removal of a non-existing directory during removal of packages - #7106#7106**:
    * Reviewed in session
  * [#7108](https://github.com/ocaml/opam/issues/7108) - **opam show --normalise doesn't do anything when used in conjunction with --raw #7108**:
    * Raja to look up how to simply do that
  * [#7110](https://github.com/ocaml/opam/issues/7110) - **opam install --no-lint #7110**:
    * [comment #7110](https://github.com/ocaml/opam/issues/7110#issuecomment-5496529994)
    * [linting categories issues #7118](https://github.com/ocaml/opam/issues/7118)

## 2026-08-25

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Release
  * 2.6.0.beta1 released last week
  * There is 1 regression, to fix for a beta2
  * The planned schedule is
    * beta2: 28/08
    * rc: 07/09
    final: 16/09

### Backlog
  * [#7084](https://github.com/ocaml/opam/issues/7084) - **OpamFilename.parse_patch: change labelled argument name and type - #7084#7084**:
    * Raja to review
  * [#7085](https://github.com/ocaml/opam/issues/7085) - **Use /dev/null on both Unix and Windows when setting GIT_CONFIG_* - #7085#7085**:
    * Some checks need to be done by Kate to undraft the PR
  * [#7086](https://github.com/ocaml/opam/issues/7086) - **Improve the performance of OpamStd.Env.Name.{equal,compare} on Windows - #7086#7086**:
    * Kate to polish the PR
  * [#7087](https://github.com/ocaml/opam/issues/7087) - **nix should be the os-family for both nixos and for users requesting Nix #7087**:
      * [comment #7087](https://github.com/ocaml/opam/issues/7087#issuecomment-5507037729)
    * [#4440](https://github.com/ocaml/opam/issues/4440) - **depexts: Find the optimal scheme for conf-* packages for maxium coverage and non-overlaping**:
      * [comment #4440](https://github.com/ocaml/opam/issues/4440#issuecomment-5507047931)
  * [#7088](https://github.com/ocaml/opam/issues/7088) - **Make memoised mutable structure explicitly lazy**:
    * [comment #7088](https://github.com/ocaml/opam/pull/7088#issuecomment-5410871561)
    * [issue opened #7125](https://github.com/ocaml/opam/issues/7125)
  * [#7089](https://github.com/ocaml/opam/issues/7089) - **Disable developer mode in reftests**:
    * [comment #7089](https://github.com/ocaml/opam/issues/7089#issuecomment-5412387264)
    * [opened issue #7104](https://github.com/ocaml/opam/issues/7104)
  * [#7090](https://github.com/ocaml/opam/issues/7090) - **Disable git's fsmonitor on repositories managed by opam**:
    * [comment #7090](https://github.com/ocaml/opam/pull/7090#discussion_r3853368324)
  * [#7096](https://github.com/ocaml/opam/issues/7096) - **Harden the release script against known sshpass instability - #7096**:
    * Reviewed in session
  * [#7097](https://github.com/ocaml/opam/issues/7097) - **Reproducible windows release**:
    * Review in session
    * [comment #7097](https://github.com/ocaml/opam/pull/7097#pullrequestreview-5019511122)
  * [#7101](https://github.com/ocaml/opam/issues/7101) - **Stop scanning opam projects recursively for nautht**:
    * [comment #7093](https://github.com/ocaml/opam/issues/7093#issuecomment-5507079633)
  * [#7100](https://github.com/ocaml/opam/issues/7100) - **Make the GC work harder on low-end hardware instead of calling Gc.compact**:
    * [opened issue #7126](https://github.com/ocaml/opam/issues/7126)

## 2026-08-18

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
  * [#7027](https://github.com/ocaml/opam/issues/7027) - **Parallelise removal of the build dir while other things are being built/installed**:
    * [#7027 comment]}(https://github.com/ocaml/opam/issues/7027#issuecomment-5358563227)
  * [#7032](https://github.com/ocaml/opam/issues/7032) - **opam repo does not follow the 'redirect' field **:
    * [#7032 comment](https://github.com/ocaml/opam/issues/7032#issuecomment-5358593351)
  * [#6468](https://github.com/ocaml/opam/issues/6468) - **depext: enforce dry run for non query commands**:
    * Raja to answer the review
  * [#7034](https://github.com/ocaml/opam/issues/7034) - **Factorise OpamSystem.remove_file**:
    * [#7034 comment](https://github.com/ocaml/opam/pull/7034#issuecomment-5358721478)
    * Issues created to to clean `OpamSystem` [#7093](https://github.com/ocaml/opam/issues/7093)
  * [#6831](https://github.com/ocaml/opam/issues/6831) - **Mitigate DNF explosion for depends field with disjoint disjunctions - #6831**:
    * TODO: add tests & some benchs
  * [#7041](https://github.com/ocaml/opam/issues/7041) - **opam switch list doesn't display things on the same number of columns on Unix vs. Windows**:
    * closing
  * [#7052](https://github.com/ocaml/opam/issues/7052) - **Upgrade the autoconf generated files to 2.72**:
    * [#7052 comment](https://github.com/ocaml/opam/pull/7052#pullrequestreview-4995391441)
  * [#6867](https://github.com/ocaml/opam/issues/6867) - **Update cmdliner vendor to 2.1.1**:
    * Kate & Raja to review
  * [#7054](https://github.com/ocaml/opam/issues/7054) - **repository set-url fails when Git fsmonitor leaves a socket under .git**:
    * Kate to look at
  * [#7055](https://github.com/ocaml/opam/issues/7055) - **Can't download anything via wget**:
    * [#7055 comment](https://github.com/ocaml/opam/issues/7055#issuecomment-5372589415)
  * [#7065](https://github.com/ocaml/opam/issues/7065) - **Modifying opam repository files containing CRLF makes opam update fail**:
    * Kate to dig on
  * [#6890](https://github.com/ocaml/opam/issues/6890) - **Parallel read/write of internal files on Windows**:
    * [#6890 comment](https://github.com/ocaml/opam/issues/6890#issuecomment-5372619776)
  * [#7074](https://github.com/ocaml/opam/issues/7074) - **opam admin repo upgrade generates ocaml packages not reflecting the repository current ones**:
    * [#7074 comment](https://github.com/ocaml/opam/issues/7074#issuecomment-5331209069)
  * [#7077](https://github.com/ocaml/opam/issues/7077) - **When fixing global config switch list, global switches are not fixed**:
    * [#7077 comment](https://github.com/ocaml/opam/issues/7077)

## 2026-08-17

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Nathan ([@NathanReb](https://github.com/NathanReb))

*TOWRITE*

## 2026-08-10

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2026-07-13

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2026-07-06

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2026-07-03

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

*TOWRITE*

## 2026-06-29

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog

* [#6978](https://github.com/ocaml/opam/issues/6978) - **Stop the opam 1.2 to 2.0 repository upgrade process from downloading packages without checksums to add a non-trusted md5**:
  * Raja reviewed, update in session, reviewed in session
  * unlocks [#6972](https://github.com/ocaml/opam/issues/6972), [#6947](https://github.com/ocaml/opam/issues/6947), [#6983](https://github.com/ocaml/opam/issues/6983) (to update)
* [#6938](https://github.com/ocaml/opam/issues/6938) - **Add root and rootexec sections to .install files**:
 * This PR needs an update on checks about lib/bin/etc directories, and it will be good to go
 * Raja or Brian will do it
* [#6941](https://github.com/ocaml/opam/issues/6941) - **Reftests add repository layout test**:
  * It needs some update and it ill be good to go
  * Required for [#6625](https://github.com/ocaml/opam/issues/6625)
* [#6625](https://github.com/ocaml/opam/issues/6625) - **Improve performance of opam update/init by changing the structure of the internal http opam repositories (use the tar.gz as-is)**:
  * Once [#6941](https://github.com/ocaml/opam/issues/6941) merged, Raja will update it and Kate to review it
* [#6931](https://github.com/ocaml/opam/issues/6931) - **Calling opam <plugin> that require DLLs installed via the depexts system fail on startup on Windows**:
  * [comment#6931](https://github.com/ocaml/opam/issues/6931#issuecomment-4834511861)
* [#6932](https://github.com/ocaml/opam/issues/6932) - **Allow dynlinked executables to be ran more easily on native shells**:
  * This a big good feature to have
* [#6930](https://github.com/ocaml/opam/issues/6930) - **added return 0 for zsh to prevent leaking error codes**:
  * Updated & reviewed in session
* [#3709](https://github.com/ocaml/opam/issues/3709) - **ctrl-c not reliable on opam 2.0.2 during installation**:
  * [comment#3709](https://github.com/ocaml/opam/issues/3709#issuecomment-4834595505)
* [#6933](https://github.com/ocaml/opam/issues/6933) - **Add support for terminal resizing detection on Solaris/Illumos**:
  * Reviewed in session
* [#6936](https://github.com/ocaml/opam/issues/6936) - **Fix opam config subst handling of absolute paths**:
  * Reviewed & updated in session
* [#6859](https://github.com/ocaml/opam/issues/6859) - **Update PATH in place in env hook**:
  * Same conclusion that in previous [comment#6859](https://github.com/ocaml/opam/pull/6859#pullrequestreview-3915669367)
* [#6956](https://github.com/ocaml/opam/issues/6956) - **reftest: add '.install' exhaustive test for all fields**:
  * Raja to update
* [#6935](https://github.com/ocaml/opam/issues/6935) - **Lock file does not use disjunction for transitive dependencies of with-doc and with-dev-setup**:
  * [comment#6935](https://github.com/ocaml/opam/issues/6935#issuecomment-4834634950)
* We added a `AREA:LOCK` label as there is a lot of issues lock feature related
* [#6937](https://github.com/ocaml/opam/issues/6937) - **opam update fails between 4ae3c774e4 and latest master: OpamSystem.Internal_patch_error("Patch \"in directory /home/edwint/.opam/repo/test\" does not apply cleanly.")**:
  * [comment#6937](https://github.com/ocaml/opam/issues/6937#issuecomment-4834679282)

## 2026-06-22

*No meeting*

## 2026-06-15

*No meeting*

## 2026-06-08

*No meeting*

## 2026-06-01

*No meeting*

## 2026-05-25

*No meeting*

## 2026-05-18

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), NathanReb ([NathanReb](https://github.com/NathanReb))

Kate will take a medical break for 6 weeks, we discussed organisation for that time

## 2026-05-11

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), NathanReb ([NathanReb](https://github.com/NathanReb))

### Backlog
* [#6881](https://github.com/ocaml/opam/issues/6881) - **Test and document reinit --cygwin-extra-packages**:
  * [comment#6881](https://github.com/ocaml/opam/issues/6881#issuecomment-4371690585)
* [#6910](https://github.com/ocaml/opam/issues/6910) - **Remove unnecessary use of chdir**:
  * Raja to review
* [#6923](https://github.com/ocaml/opam/issues/6923) - **Offer to remove autopin pkgs on install failure**:
 * To look ate after chdir PR [#6910](https://github.com/ocaml/opam/issues/6910)
* [#6927](https://github.com/ocaml/opam/issues/6927) - **GHA: trigger CI upon changes in doc/**:
  * Reviewed in session
* [#6928](https://github.com/ocaml/opam/issues/6928) - **Add the lib-tests target to the main Makefile**:
  * Reviewed in session
* [#6890](https://github.com/ocaml/opam/issues/6890) - **GHA: occasional failures in legacy-local on Windows**:
  * Windows issue, to investigate
* [#6921](https://github.com/ocaml/opam/issues/6921) - **docs(man): homogenise references highlighting**:
  * Ok to have in bold all non replaceable elements (environment variables, etc.)
  * [comment#6921](https://github.com/ocaml/opam/pull/6921#issuecomment-4420761498)
* [#6930](https://github.com/ocaml/opam/issues/6930) - **added return 0 for zsh to prevent leaking error codes**:
  * [comment#6930](https://github.com/ocaml/opam/pull/6930#issuecomment-4430196164)
* TODO: open an issue to move `OpamRepositoryPath` to `opam-format`
* [opam2web#255](https://github.com/ocaml-opam/opam2web/pull/255) - **Add a link to the API index and man-pages to the Documentation drop-down menu**:
  * Reviewed in session
* [opam2web#256](https://github.com/ocaml-opam/opam2web/pull/256) - **Show the link to the documentation on the package pages, if set**:
  * Reviewed in session

## 2026-05-04

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), NathanReb

### Backlog
* [#6910](https://github.com/ocaml/opam/issues/6910) - **Remove unnecessary use of chdir**:
  * Almost done
  * Issue opened [#6985](https://github.com/ocaml/opam/issues/6985) to discuss `opam install .` confirmations
* [#5367](https://github.com/ocaml/opam/issues/5367) - **TODO: Document a little better the behaviour of filters in depopts**:
  * External contribution [#6920](https://github.com/ocaml/opam/issues/6920) - **Improve visibility of depopts filter note in documentation**: Good to merge
* [#6919](https://github.com/ocaml/opam/issues/6919) - **Add a prefix field to .install files**:
  *  We discussed how to add the prefix information
* [#6921](https://github.com/ocaml/opam/issues/6921) - **docs(man): homogenise references highlighting**:
  * [comment#6921](https://github.com/ocaml/opam/pull/6921#issuecomment-4388453704)
* [#5692](https://github.com/ocaml/opam/issues/5692) - **RFC: allowing adding npm packages (and potentially others) as depexts**:
  * Kate will answer
* [opam2web#255](https://github.com/ocaml-opam/opam2web/pull/255) - **Add a link to the API index and man-pages to the Documentation drop-down menu**:
  * Queued on other PRs

## 2026-04-28

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6881](https://github.com/ocaml/opam/issues/6881) - **Test and document reinit --cygwin-extra-packages**:
  * Waiting for answer
* [#6884](https://github.com/ocaml/opam/issues/6884) - **opam pin edit doesn't display the current opam file of the repository**:
  * It is something that we want to fix, not a priority
* [#6883](https://github.com/ocaml/opam/issues/6883) - **Standardise allocating c stubs**:
  * David to reveiw, then Kate to finalise
* [#6890](https://github.com/ocaml/opam/issues/6890) - **GHA: occasional failures in legacy-local on Windows**:
  * It is a possible race condition
* [#6896](https://github.com/ocaml/opam/issues/6896) - **OpamFilename.might_escape ~sep:Unspecified: Fix escape detection on Windows**:
  * Closed in session
* [#6900](https://github.com/ocaml/opam/issues/6900) - **Request: switch to immutable releases for github**:
  * [comment#6900]()https://github.com/ocaml/opam/issues/6900#issuecomment-4834746346
* [#6905](https://github.com/ocaml/opam/issues/6905) - **GHA depexts improvements**:
  * Merged in session
* [#6907](https://github.com/ocaml/opam/issues/6907) - **opam-installer has dependency cycles in some contexts**:
  * [comment#6907](https://github.com/ocaml/opam/issues/6900#issuecomment-4834746346)
* [#6908](https://github.com/ocaml/opam/issues/6908) - **depexts package names are not subject to %{var}% expansion**:
  * This is an opam3 feature
* [#6873](https://github.com/ocaml/opam/issues/6873) - **Nushell support**:
  * Ongoing PR
* [#5872](https://github.com/ocaml/opam/issues/5872) - **ocamlopt defaults to system install on OCaml 5 bytecode-only architectures**:
  * The update is a follow up by Daniel
* [#6909](https://github.com/ocaml/opam/issues/6909) - **failure upgrading menhir on Windows**:
  * [comment#6909](https://github.com/ocaml/opam/issues/6909#issuecomment-4834991911)
* [#6906](https://github.com/ocaml/opam/issues/6906) - **Remove the build directory as soon as possible when installing a package**:
  * Reviewed in session
* [#6910](https://github.com/ocaml/opam/issues/6910) - **Remove unnecessary use of chdir**:
  * Finished soon
  * There is the related PR opam-publish opened, and Kate will take a look at opam-rt
* [#6625](https://github.com/ocaml/opam/issues/6625) - **Improve performance of opam update/init by changing the structure of the internal http opam repositories (use the tar.gz as-is)**:
  * It will be split on several PRs

## 2026-04-20

*No meeting*

## 2026-04-13

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), NathanReb ([NathanReb](https://github.com/NathanReb))

* [#6625](https://github.com/ocaml/opam/issues/6625) - **Improve performance of opam update/init by changing the structure of the internal http opam repositories (use the tar.gz as-is)**:
  * Ongoing work
  * We had an [answer](https://github.com/ocaml/opam/pull/6625#discussion_r3050484933) for tar library use
* [#6873](https://github.com/ocaml/opam/issues/6873) - **Nushell support**:
  * Kate reviewed it partially
  * Added in 2.6 milestone
* [#6878](https://github.com/ocaml/opam/issues/6878) - **Dependency lower bounds spring cleanup**:
  * Raja to review
  * CI to fix
* [#6864](https://github.com/ocaml/opam/issues/6864) - **Reorder the list of actions by increased priority**:
  * [comment#6787](https://github.com/ocaml/opam/pull/6864#discussion_r3482230047)
  * [comment#6878](https://github.com/ocaml/opam/pull/6864#issuecomment-4236463984)
* [#6600](https://github.com/ocaml/opam/issues/6600) - **Some commands aren't resistent to missing source directory of pinned packages**:
  * Nathan can take a look
* [#6833](https://github.com/ocaml/opam/issues/6833) - **opam pin add doesn't upgrade local git repository when the package was already pinned on the same location**:
  * Nathan can take a look
* [#6879](https://github.com/ocaml/opam/issues/6879) - **Remove support for building opam with OCaml 4.08, 4.09 and 4.10**:
  * Reviewed in session
* [#6880](https://github.com/ocaml/opam/issues/6880) - **uname: register roots for intermediate strings to avoid GC corruption**:
  * Kate to review

### Security concerns
  * Discussion on some security issues

## 2026-04-06

*No meeting*

## 2026-03-30
Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6440](https://github.com/ocaml/opam/issues/6440) - **Save disk space by only caching dev packages into the internal 'sources' directory**:
  * Updated by kate
  * Raja to review
* [#6874](https://github.com/ocaml/opam/issues/6874) - **Follow symlinks transparently in get_diff**:
  * [comment#6874](https://github.com/ocaml/opam/pull/6874#issuecomment-4162199667)
* [#6873](https://github.com/ocaml/opam/issues/6873) - **Nushell support**:
  * [comment#6873](https://github.com/ocaml/opam/pull/6873#issuecomment-4162375763)

### Discussions
#### [#6625](https://github.com/ocaml/opam/issues/6625) - **Store repositories as archive internally**:
  * Follow up of the big rewriting

## 2026-03-23
Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog

* [#6870](https://github.com/ocaml/opam/issues/6870) - **Opam publish gets confused when run automatically after being installed**:
  * issue hold, not reproducible
* [#6454](https://github.com/ocaml/opam/issues/6454) - **opam switch create ocaml-base-compiler does not take the latest version of ocaml-base-compiler**:
  * API discusssions, fixed

### Discussions

#### Github repository
* Do we want to have another repository out of Github
  * It would be nice to have a mirror on [codeberg](https://codeberg.com)
  * We don't need to set up the whole setup, especially CI, we can test PR on our personal Github repositories
  * We will see how to handle issues & PR as things unfold
    * issues: once resolved, open one on Github and refer to codeberg one
    * PRs: once finished, backport it to Github
  * We'll create the org `ocaml` and the repo `opam`, and discuss with the foundation about it.

#### [#6625](https://github.com/ocaml/opam/issues/6625) - **Store repositories as archive internally**:
  * Follow up of the big rewriting

## 2026-03-16

Present: Brian ([@WardBrian](https://github.com/WardBrian), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog

* [#6862](https://github.com/ocaml/opam/issues/6862) - **specify Windows version for windows.h**:
  * [comment#6862](https://github.com/ocaml/opam/pull/6862#issuecomment-4067855141)
* [#6866](https://github.com/ocaml/opam/issues/6866) - **OpamDarcs: remove Num patches fallback**:
  * [comment#6866](https://github.com/ocaml/opam/pull/6866#issuecomment-4071738692)
* [#6865](https://github.com/ocaml/opam/issues/6865) - **opam admin should support `add-conflict`**:
  * [comment#6865](https://github.com/ocaml/opam/issues/6865#issuecomment-4067751683)
* [#4227](https://github.com/ocaml/opam/issues/4227) - **opam install/pin from opam file**:
  * [comment#4227](https://github.com/ocaml/opam/issues/4227#issuecomment-4070980819)
* [opam-file-format#65](https://github.com/ocaml/opam-file-format/pull/65) :
  * Raja to review

### Discussions
#### Brian
  * Brian wants to help on some issues on opam
  * We did a presentation tour, chatted on how the team works, how PRs are organised, etc.
  * Current PRs are mainly on `cmdliner` support on opam, cf. [#6854](https://github.com/ocaml/opam/issues/6854), [#6867](https://github.com/ocaml/opam/issues/6867), [#6868](https://github.com/ocaml/opam/issues/6868), [#6869](https://github.com/ocaml/opam/issues/6869)

#### [#6625](https://github.com/ocaml/opam/issues/6625) - **Store repositories as archive internally**:
  * Follow up of the big rewriting

## 2026-03-09
Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#4227](https://github.com/ocaml/opam/issues/4227) - **opam install/pin from opam file**:
  * [comment#4227](https://github.com/ocaml/opam/issues/4227#issuecomment-4023877224)
* [#6859](https://github.com/ocaml/opam/issues/6859) - **Update PATH in place in env hook**:
  * [comment#6859](https://github.com/ocaml/opam/pull/6859#pullrequestreview-3915669367)
* [#6862](https://github.com/ocaml/opam/issues/6862) - **specify Windows version for windows.h**:
  * We need to ask david for advice
  * Kate will test
* [#6863](https://github.com/ocaml/opam/issues/6863)/[#6864](https://github.com/ocaml/opam/issues/6864) - **Actions list order**:
  * Simple review in session, seems ok.
* opam-publish : 3.0.0 released
* opam-file-format: Kate will propose a PR for [menhir dependency #64](https://github.com/ocaml/opam-file-format/issues/64)

## 2026-03-02

*No meeting*

## 2026-02-23

*No meeting*

## 2026-02-16

*No meeting*

## 2026-02-09

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou)), Chukwuma ([@aguluman](https://github.com/aguluman))

### Backlog

* [#6489](https://github.com/ocaml/opam/issues/6489)
  * There is a pain points on read only system that fails with depexts, the discussed solution is to add a read-only check for sandboxed envrionment that doesn't check for depexts

* [#6849](https://github.com/ocaml/opam/issues/6849)
  * Definitively good to have!

* opam-publish
  * Several PRs that Raja needs to review

## 2026-02-02

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6844](https://github.com/ocaml/opam/issues/6844) - **Correct maintainership assertion in README.md**:
  * [comment#6844](https://github.com/ocaml/opam/pull/6844#issuecomment-3836938862)
* [#6845](https://github.com/ocaml/opam/issues/6845) - **Add a MAINTAINERS file**:
  * [comment#6845](https://github.com/ocaml/opam/pull/6845#issuecomment-3836965571)
  * `ocaml/opam-dev` team is part of projects: opam, opam-file-format, opam.ocaml.org, platform-blog
  * `ocaml-opam/developers` team is part of: opam2web, opam-user-setup, opam-compiler, opam-publish, opam-rt, opam-0install-solver, ocaml-mccs
    * in all those projects, add personally users and remove the team
  * Propagate a maintenance file in all those projects could help users to know who to ping
* [#6850](https://github.com/ocaml/opam/issues/6850) - **opam remove leaves a package as "restorable"**:
  * Kate & Raja to dig on it
* [#6851](https://github.com/ocaml/opam/issues/6851) - **Show a working opam switch create command when opam init fails to create the default switch**:
  * Kate will add a test then Raja will review (looks good on the idea)
* [#6852](https://github.com/ocaml/opam/issues/6852) - **Display the origin opam repository when installing a package available in several repositories**:
  * [comment#6852](https://github.com/ocaml/opam/issues/6852#issuecomment-3837118518)
* [#6854](https://github.com/ocaml/opam/issues/6854) - **Source compatibility with newer cmdliner versions**:
  * Raja to review
* [#5884](https://github.com/ocaml/opam/issues/5884) - **opam install should cleanup the build directory right after a successful install instead of waiting until the end of the command**:
  * It would help remove OOM kills of OCSF jobs (all in RAM)
* [#6849](https://github.com/ocaml/opam/issues/6849) - **Internal OpamCmdliner lagging behind, missing fixes in upstream cmdliner**:
  * [comment#6849](https://github.com/ocaml/opam/issues/6849#issuecomment-3837135041)
* 6846 - **document raw-field syntax more prominently**:
  * [comment#6846](https://github.com/ocaml/opam/pull/6846#issuecomment-3837207403)
  * Kate or Raja to split the PR
* [opam-publish#199](https://github.com/ocaml-opam/opam-publish/issues/199) - **Query fork name from GH to support users who have a custom 'opam-repository' repo**:
  * Raja to review
* [opam-publish#200](https://github.com/ocaml-opam/opam-publish/issues/200) - **Using opam-publish to publish changes to your own opam-repository**:
  * Raja to catch up

## 2026-01-26

*No meeting*

## 2026-01-19

Present: Kate ([@kit-ty-kate](https://github.com/kit-ty-kate)), Raja ([@rjbou](https://github.com/rjbou))

### Backlog
* [#6693](https://github.com/ocaml/opam/issues/6693) - **opam > 2.1 changes the timestamp on source files**:
  * #4823 changed OCaml code to perform some actions on files and directories, and this is affecting timestamps. They should be ketp.
* [#6440](https://github.com/ocaml/opam/issues/6440) - **Save disk space by only caching dev packages into the internal 'sources' directory**:
  * Kate finished the PRs, the tests need to be updated (promote)
  * Raja to review it
* [#6841](https://github.com/ocaml/opam/issues/6841) - **add license as a possible field for opam list**:
  * Kate reviewed, the PR need to be split : one for the doc (to be merged quickly), one for license addition
  * It highlighted the need to have a test for opam list.
* [#6842](https://github.com/ocaml/opam/issues/6842) - **Make tags more visible and explorable**:
  * [comment#6842](https://github.com/ocaml/opam/issues/6842#issuecomment-3750444241)
* [#6843](https://github.com/ocaml/opam/issues/6843) - **Multiple mingw architectures resolved with 0install**:
  * Kate will check that it is the same issue than [#6674](https://github.com/ocaml/opam/issues/6674)
* [opam2web#251](https://github.com/ocaml-opam/opam2web/issues/251) - **Tags discoverability**:
  * [comment#251](https://github.com/ocaml-opam/opam2web/issues/251#issuecomment-3836864962)
* [opam2web#252](https://github.com/ocaml-opam/opam2web/issues/252) - **lowercase opam where appropriate**:
  * [comment~252](https://github.com/ocaml-opam/opam2web/pull/252#issuecomment-3836901395)
  * Cleaning issue[opam2web#253](https://github.com/ocaml-opam/opam2web/issues/253)

## Security mail

Discussion about the mail of the OCaml Security Team

## 2026-01-12

_No meeting_

## 2026-01-05

_No meeting_
