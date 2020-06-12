# Opam Dev Meeting (7th May 2020)

## Agenda

- Labelling issues:
  * for 2.1.0 release; what is our convention? Is the milestone in sync?
  * priority issues (e.g. from opam-repository team)
  * outbound priority issues for 2.2, is there a milestone/label for this?
- What known issues are missing and need to be filed (such as verbose output from solver)
- What's missing from our CI matrix? 
  - Use FreeBSD Cirrus/Travis support?
- Take decisions on outstanding issues:
  - what to do about opam depext changing semantics from 2.0 to 2.1
  - `opam install` behaviour with default lockfiles.
  - opam binary installer not installing opam-installer.
  - [#4097](https://github.com/ocaml/opam/pull/4097) - can we bump the deps to a modern compiler and use an ocaml-secondary-compiler to build opam as with dune.
- Progress reports on the [2.1.0 release checklist](https://github.com/ocaml/opam/wiki/Release-2.1.0) from everyone.
- If there is time: general issue tracker sweep (defer to next meeting if not).

# Meeting Notes

Attendees: @rjbou @avsm @dra27 @altgr @samoht. Notes taken by @dra27, edited by @avsm

## issue closing

General move to close down issues to have a more focussed issue tracker
- @avsm Need an issue triage prior to beta
- prioritise internal reports from team vs platform/infra/opam-repository maintainer reports vs general public since these impact the central workflow (merging to opam-repo)
- convert release checklist into issues
- too many labels on the issue tracker since many are historical. What's working at the moment?
- @samoht comparing with ocamlformat labelling - some labels for state/lifecycle and some for type
- @avsm suggesting using GitHub Projects - comparison with https://github.com/realworldocaml/book/projects/1
- Project pages can be made private, even on a public repository
- @rjbou: many older issues are smaller discussions; @avsm making point as on ocaml/ocaml that the triage needs to be bounced back to the reporter.
- @avsm suggested that discussion should take place and the result should then close that issue but with a new maintainer-managed issue opened to resolve what will then happen. So the original issue discusses the problem and the new issue discusses the solution.
- @AltGr pointing out that closed issues are of course still searchable. @AltGr also mentioned the closing bot
- @avsm agreeing that we should do this - the bot is a good idea and is working well on ocaml/ocaml and opam-repository.
- @avsm suggested garbage collecting unused labels; leave the current labels as they; introduce some 2.1 labelling, e.g. a label for 2.1-performance-improvements; 2.1-switch-invariants
- Key thing with the new issues is that the maintainer of the issue must keep its description current - for example, the dune file generation feature.
- @dra27 pointing out positive benefits of the bot on ocaml/ocaml
- @avsm 2.1 label for quality-of-life improvements
- @dra27 labelling for issues in infrastructure elsewhere - ocaml/infrastructure
- **Actions:** deploy the stale issue bot next week (@avsm)
- **Actions:** sweep of the labels (@avsm)
- Using locked issues initially - then open them for discussion later
- **Action: ** @avsm will create the initial priority issues and then others chime in to edit them later

## Missing issues

- @avsm asking what is on todo which isn't on issue list
- @rjbou a lot! Generally 2.1 things
- @avsm label for priority issues
- @dra27 suggesting self-assigning issues to offload todo lists
- @avsm creating a milestone for 2.2.0~alpha milestone - e.g. for dune generation feature
- **Action: ** @rjbou to check for missing issues on todo list and file on public tracker
- Note @rjbou: there are few things in personal notes

## Outstanding issues

### depext
- @avsm deprecate the depext plugin?
- @AltGr - filtering on availability of system packages
- @dra27 - what does deprecation mean in terms of supporting 2.0 repository?
- @avsm - semantics differences between the two
- @avsm - ability to install dependencies of the current packages only (for dune builds)
- @samoht - defaults in interactive need to be the best possible defaults for users who don't really read the messages
- @avsm/@rjbou - non-interactive installations
- @AltGr - fear of non-interactive requests intended for CI being used by user's and then invoking package manager in sudo. @avsm recommending keeping the infrastructure that there's still a step to install or enable depexts. @samoht concern with relying on messages to warn.
- @avsm - push not enable to depext plugin by default, but have clear steps to turn it on.
- @AltGr - depext without sudo mode is available, but not used by default
- @avsm proposing conservative solution - depext not on by default; so sudo not invoked by default in opam 2.1 but with instructions for how to enable it.
- **Actions:** @AltGr to check precise details of defaults for next meeting

## Lockfiles

- Lockfiles still require solver because of os-specific packages - solver still invoked and opam-repository is still capable of breaking it therefore.
- @avsm - get three projects (definitely including Irmin as it has the problematic case of multi-OS dependencies) to use lockfiles and confirm that it works.
- @avsm - concern that the feature sets expectation too high (npm-style) when it clearly doesn't provide a portable lockfile.
- @AltGr - also uses lockfiles on a shell-script deployment system he runs using opam, so thats another candidate
- @avsm - partially evaluate the solver?
- @AltGr - could possibly increase the detail of the lockfile as it runs on different architectures
- @avsm - use cases: irmin binary and @AltGr's server deployment

## binary installer not installing opam-installer

- `install.sh` only installs `opam`, not `opam-installer` - @avsm suggesting integrating the `opam-installer` command as a command within opam itself. @AltGr suggesting busybox style for opam-installer as a symlink.
- **Actions:** @avsm to create an issue

## Base language support

- @dra27 not initially convinced of premise of the issue
- Possible switching of minimum version to something more recent, perhaps match dune. This only affects the binary and not the supported switch ranges.
- Reasoning is to lower our test matrix since we rarely test new releases built with (e.g.) 4.02.3 and distros have moved on.
- @avsm can modernise codebase and use newer OCaml features. @Altgr likes this.
- @samoht defer the change until after 2.1 release?
- Warning-free build wanted using modern opam
- Switching repo files to opam 1.2 format is overdue now
- **Actions:** All to do research and take decision on the next dev meeting.
