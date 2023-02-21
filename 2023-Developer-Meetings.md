## 2023-02-21
Present: 
- Issue [#5439](https://github.com/ocaml/opam/issues/5439) - `configure` issue spotted dealing with PR [#5437](https://github.com/ocaml/opam/pull/5437)
- Issue [#5440](https://github.com/ocaml/opam/issues/5440) - corrupt root following out-of-disk condition
  - Can be mitigated as part of PR [#5417](https://github.com/ocaml/opam/pull/5417) adding atomic updates to files?
- Issue [#5443](https://github.com/ocaml/opam/issues/5443) - possible issue with parallel download code on Windows?
- Issue [#5445](https://github.com/ocaml/opam/issues/5445) - no-op when local vcs directory doesn't have an opam file
- Issue [#5446](https://github.com/ocaml/opam/issues/5446) - change default behaviour for `opam` command
- @dra27: wind minimum version of OCaml forward to 4.08?
  - Previously looked at July 2021, with 4.08 for the state, repository and client libraries; 4.03 for core, format and installer
  - Impact now looks near-zero, looking at revdeps in opam-repository
Next meeting: 2023-02-27 13:00 UTC

## 2023-02-06
Present: David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))
- Issue [#5432](https://github.com/ocaml/opam/issues/5432) `opam pin` failing in snapcraft
  - Quick comment back to make progress - it really doesn't appear to be `opam` issuing the exit code
- PR [#5436](https://github.com/ocaml/opam/pull/5436) - `sys-pkg-manager-cmd` field replacing global variable
  - Discussion on implementation - referred back to notes from 6 Jan
  - @dra27: that field then gives the place for Cygwin setup as well.
- Active branches:
  - @rjbou: `:installed` variable for depexts: implementation in progress
  - @rjbou: redirection of opam roots when the default path has a space: implementation in progress
  - @dra27: having a look at delaying the Cygwin installation to later in `opam init` (ultimate aim would be to install it just as the first switch is created).
- PR [#5374](https://github.com/ocaml/opam/pull/5374) is blocking [#5356](https://github.com/ocaml/opam/pull/5356)
  - The latter (fixing case-preserving environment updates for Windows) needs custom comparison functions for some of the `List` functions which is part of #5374.

Next meeting: 2023-02-13 13:00 UTC

## 2023-01-30
Present: David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))
- Issue [#5426](https://github.com/ocaml/opam/issues/5426) - producing a lockfile without installing the package
  - @rjbou: definitely easy to have it that the package itself isn't installed, but the switch needs the dependencies installed
  - @dra27: is this more that it's a outputting the solver results?
  - @rjbou: this is possible, but the current lock implementation provides the assurance that the lockfile works (because it was installed in the switch)
  - @kit-ty-kate: what if that assurance has come from, say, CI, i.e. is verified externally?
  - @rjbou: this could be done, yes - it's a new locking mechanism, though
  - @dra27: I think if we do this it would be an _alternate_ way of locking, rather than replacing the existing switch-based mechanism
  - Conclusion: it's a good feature; but it's a different locking mechanism from the current one. No issue if the dependencies are already installed in the switch.
  - **Action**: @dra27 write back on the issue
- PR [#4859](https://github.com/ocaml/opam/pull/4859) - Software Heritage PR; in particular [the recent comment from @rdicosmo](https://github.com/ocaml/opam/pull/4859#issuecomment-1403300200)
  - Standardisation effort for SWHID
  - Something to be looking at post 2.2.0 when it's actually deployed
  - At present, the packages are uploaded (as part of @zapaschcanon's work). They are *already* crawling opam-repository (this was the backdrop for the previous opam-repository PRs). The opam side is then what we're adding in 2.2.0.
  - Key point (previously missed by @dra27) is that the archives are _already_ being constantly archived, the infrastructure to add SWHIDs to opam files will then allow opam users to retrieve them (i.e. we don't actually need to do anything at the moment to keep the archive alive)
- `.ocamlinit` issue from OPAM 1.x (`Unbound module Topdirs` error from OPAM-generated `.ocamlinit`)
  - While explaining that the issue should be affecting OCaml 5.0 as well, @dra27 realised the PR in trunk OCaml that's triggered this
  - Suggest bouncing this back to ocaml/ocaml in order to allow possible changes before 5.1 is branched (@kit-ty-kate opened [ocaml/ocaml#11979](https://github.com/ocaml/ocaml/issues/11979)).

Next meeting: 2023-02-06 13:00 UTC

## 2023-01-23
Present: David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))
### General triage of issues for clearing the 2.2.0 project
- Issue [#4989](https://github.com/ocaml/opam/issues/4989) and PR [#5069](https://github.com/ocaml/opam/pull/5069) - ready to merge, but needs an issue to add a warning for when synopsis is empty.
- PR [#5039](https://github.com/ocaml/opam/pull/5039) - bump to 2.3 as an improvement to `OPAM_LAST_ENV`.
- Issue [#5421](https://github.com/ocaml/opam/issues/5421) - not sure this needs to be addressed for 2.2, given that upstream OCaml doesn't officially support MSYS2. Bumped to 2.3.
- PR [#5381](https://github.com/ocaml/opam/pull/5381) - resolution for next steps on 14 Dec. Bumped to 2.3.
- Issue [#5339](https://github.com/ocaml/opam/issues/5339) - worth pushing [djs55/ocaml-sha#58](https://github.com/djs55/ocaml-sha/pull/58) along; possibly also worth putting in a src_ext patch so that `make cold` works for OpenBSD. Yes - this should be patched. Upstream PR merged during the meeting! So just a `src_ext` version bump needed.
- PR [#5260](https://github.com/ocaml/opam/pull/5260) - silencing errors on env_hooks
  - @kit-ty-kate: not at all sure that this is a good idea
  - @rjbou: there could be reasonable use-cases for suppressing errors, but in the absence of one, not objecting to leaving the PR unmerged.
  - @dra27: uneasy that hiding errors here would result in a more cross user at not receiving error messages, than a cross user at receiving too many!
  - **Action**: @dra27 to close PR
- Issue [#5163](https://github.com/ocaml/opam/issues/5163)
  - @dra27: easy to implement (certainly for Windows). I (still) think we should do this for 2.2.0
  - Agreed!
- Issue [#4891](https://github.com/ocaml/opam/issues/4891) - have we done everything we intend for 2.2?
  - Indeed - looking at adding `--force` (or changing the default and adding `--keep` or some such) to fix this properly in 2.3
- Issue [#4361](https://github.com/ocaml/opam/issues/4361), Issue [#4406](https://github.com/ocaml/opam/issues/4406) and PR [#4414](https://github.com/ocaml/opam/pull/4414) - bump to 2.3.
- Issue [#4608](https://github.com/ocaml/opam/issues/4608) and PR [#4931](https://github.com/ocaml/opam/pull/4931) - bump to 2.3
- Issue [#4373](https://github.com/ocaml/opam/issues/4373) - have we done everything we intend for 2.2?
  - Indeed
- Issue [#4272](https://github.com/ocaml/opam/issues/4272) and PR [#4996](https://github.com/ocaml/opam/pull/4996) - bump to 2.3.
  - @kit-ty-kate - we should sort out the internal representation of versions as part of this as well (they're stored as strings and then converted _every_ time they're compared)
- Issue [#5012](https://github.com/ocaml/opam/issues/5012) and PR [#5014](https://github.com/ocaml/opam/pull/5014) - bump to 2.3.

### General discussion
- @dra27: will try to convert TODO items (especially for Windows) which don't yet have issues into notes on the project board
- @kit-ty-kate: would like to ensure that opam 2.2.0 has the ability to warn the user of the need to run `opam init --reinit` (because users don't)
  - Suggestion here would be to write the _precise_ (i.e. `2.2.0~alpha`) version as a new field in the root config as part of the root upgrade
  - Future point releases inspect this and warn that `opam init --reinit` is required
- @rjbou: will need to check the workflows involving multiple root versions, etc.
- @dra27: should be just the client doing this; so sounds like it should be fine, and a good stop-gap until something like [#4414](https://github.com/ocaml/opam/pull/4414) reliably warns when scripts/hooks are out-of-date.

Next meeting: 2023-01-30 19:00 UTC

## 2023-01-17
Present: David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou)), Kate ([@kit-ty-kate](https://github.com/kit-ty-kate))
- Issue [#5415](https://github.com/ocaml/opam/issues/5415) - `opam list --external` returning too many depexts
  - issue appears to be using `--required-by` when `--resolve` would be better.
  - Issue updated and should be closeable.
- Issue [#5411](https://github.com/ocaml/opam/issues/5411) - more graceful behaviour on failed `opam update`
  - Related to this is the issue @kit-ty-kate reported from Discord yesterday (corrupted opam switch state following a crash during a switch upgrade).
  - Discussion around that - writing files atomically might mitigate that a bit further (only so far, as there are times when the directory needs to be written atomically).
  - For the issue itself, it should be possible to differentiate from a network error.
- PR [#5418](https://github.com/ocaml/opam/pull/5418) - fixing `opam switch export --freeze` w.r.t. `extra-files` with missing checksums
  - issue spotted by @kit-ty-kate working on opam-repo-ci. Idea is to have a guaranteed stage which doesn't need networking, so this issue got spotted looking at `switch export --freeze` as a way exporting this.
  - @rjbou to review.
- PR [#5414](https://github.com/ocaml/opam/pull/5414) - bug in `opam list --coinstallable`
  - Some bug fixes are bigger than others!
  - The testcase is quite long (in terms of lines), but doesn't take long to execute and maps to a real-world usage of this.
- PR [#5412](https://github.com/ocaml/opam/pull/5412) - follow-up from broken CI check in [#5405](https://github.com/ocaml/opam/pull/5405)
  - What should we do to prevent it in future?
  - @rjbou: prefer to be running tests only when needed?
  - @dra27: although here it meant we skipped? Given that they run in parallel, it wouldn't slow CI runs down to be running this one always (obviously it uses more energy)?
  - @rjbou: don't mind, if it's not clear-cut exactly what the criteria are for running it.
  - **Action**: @dra27 follow-up PR for hygiene work-flow
- PR [#5417](https://github.com/ocaml/opam/pull/5417) - robustly revertible environment updates
  - Related to [#5039](https://github.com/ocaml/opam/pull/5039)
  - @kit-ty-kate pointed out potential security hole using ``/tmp` - written back to the PR as a task
- PR [#5407](https://github.com/ocaml/opam/pull/5407) - timings for dose
  - Good to go!
- Issue [#5409](https://github.com/ocaml/opam/issues/5409) - question for backports for 2.1.5.
  - @dra27: [#5315](https://github.com/ocaml/opam/pull/5315) is a bug-fix, so clearly fine. [#5342](https://github.com/ocaml/opam/pull/5342)[#5342] is arguably a bug-fix too.
  - Back-port list updated.
- @dra27 working this week on Windows depext support
- @rjbou looking at depext configuration following on from discussion two weeks ago
- @dra27: story needed for line ending issues in repository... two possible solution; @dra27's internal monologue on it will be resolved by the time we cut the alpha!
- @dra27: OK to switch these meetings to Zoom?
  - No problem; they'll switch - we may start publishing the link once @dra27's checked the meeting settings!
- @dra27: Adopting the OCaml Code of Conduct
  - No objections - @dra27 to open a PR

Next meeting: 2023-01-17 13:00 UTC

## 2023-01-06

Present: David ([@dra27](https://github.com/dra27)), Raja ([@rjbou](https://github.com/rjbou))

- PR [#5405](https://github.com/ocaml/opam/pull/5405) - python 3 issue on macOS GHA runners
  - Suggestion from @rjbou to use `opam option` instead
- Issue [#5401](https://github.com/ocaml/opam/issues/5401) - enable shell hooks by default
  - Could make the comment in the profile file very clear about how to remove the lines
  - Could also be even more explicit about the update that has been made
- Issue [#5408](https://github.com/ocaml/opam/issues/5408)
  - Calling `opam repo set-url` twice should work - switch to git and then switch back
  - We should have a better error message - or even do a complete reset of the remote - in addition to the other fixes
- PR [#5396](https://github.com/ocaml/opam/pull/5396) - calling `Gc.compact` while evaluating the action graph
  - @dra27 keen on this solution; @rjbou suggests switching the reference to a `unit lazy` to achieve the one-shot and the API should be documented that it does a compaction.
  - @dra27 to review.
- PR [#5348](https://github.com/ocaml/opam/pull/5348) - MSYS2 PR
  - It's just waiting on the variable being renamed apropos meeting from 19 Dec, then it's good to go
  - @rjbou to update and merge
- PR [#5352](https://github.com/ocaml/opam/pull/5352) - bug fix for expansions in `build-env`
  - @dra27: can this be back-ported to 2.1 and 2.0?
  - OK for those two - open tracking issues.
- PR [#5350](https://github.com/ocaml/opam/pull/5350) - crash when updating the environment with empty string values
  - @dra27: similarly (fixes [#4840](https://github.com/ocaml/opam/pull/4840) since 2.1.1 and [https://github.com/ocaml/opam/pull/4326] since 2.0.8)
- @rjbou's 2.2 backlog (or, rather, @dra27's reviewing backlog!):
  - [#5305](https://github.com/ocaml/opam/pull/5305) - bug fix for opam root upgrading
  - [#4926](https://github.com/ocaml/opam/pull/4926) - actual root upgrade for 2.2.0~alpha
  - [#4859](https://github.com/ocaml/opam/pull/4859) - software heritage can then be merged (needs the root upgrade)
  - [#5208](https://github.com/ocaml/opam/pull/4859) - independent of these; simply needs review
- Further discussion on the depexts:
  - @rjbou: why are the `sys-pkg-manager-cmd-*` settings going in as variables rather than config fields?
  - @dra27: partly so that it _could_ be used as a variable in an opam file (🤷‍♀️) and possibly partly because we don't know all the package managers (i.e. we're adding `sys-pkg-manager-cmd-*` as a variable pattern, rather than a field)?
  - @rjbou: why don't we do this as a setting with a list? Could instead be `opam option 'sys-pkg-manager-cmd+=[msys2]["/t/l/m"]'`
  - Agreed this third iteration looks better (less pollution of the global variable list, and still configurable for Diskuv). Merge MSYS2 PR as-is for now, implement this as part of sorting out the Cygwin depext mode (and ping [@jonahbeckford](https://github.com/jonahbeckford) when that happens). At least this is churning _before_ the release!

Next meeting: 2023-01-17 13:00 UTC