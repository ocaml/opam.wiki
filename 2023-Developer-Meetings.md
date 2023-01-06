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