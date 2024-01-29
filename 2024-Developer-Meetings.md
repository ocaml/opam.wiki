**Next meeting: 05/02/2024 14:00 CET**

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