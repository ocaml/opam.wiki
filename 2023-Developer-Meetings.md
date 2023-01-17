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