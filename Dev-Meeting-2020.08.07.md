Agenda:
- review blockers:
  - opam-file-format release PR: dra27?
  - disable sandboxing PR: witing for dra & mato
  - infrastructure move, can we disable logs  (@avsm)
- opam cli spec
- ocaml compiler plugin
- opam bin 
- opam 2.1: status
  - @avsm can we not include opam-installer in images?
  - 2.1 alpha3 scheduler
- opam 2.2: recap features/roadmap for OCaml Workshop talk
- progress on opam solver survey

## Notes

Present: @dra27 @rjbou @emillon @avsm @altgr

### Blockers

#### opam-file-format release blockers

PR #23 simply needs reviewing and merging. Deferring the CRLF one till opam 2.2+

#### sandboxing blocker

@dra27 - not been able to investigate the WSL/WSL2 detection satisfactorily. Suggest proceeding with the PR as-is - the detection can improve it later by suppressing the prompt.

#### infrastructure blocker

Logs are a potential GDPR problem - for the time being, best thing seems to remove the logs and remove the "popularity" tabs.  We will replace them with objective (non-log-based) functions in the future, for example using dependency cones rather than download statistics.

## opam CLI spec

## opam plugins issues

@avsm Story for plugins supporting both opam 2.0 and 2.1 is still awkward since a binary linking to opam-libs would initialise state and then silently upgrade ~/.opam to opam 2.1 format (even if the main binary is 2.0). @dra27 - potentially can the CLI versioning help here - require the latest version of opam and use CLI versioning for users who need opam 2.0-like behaviour.

@avsm Could (should) consider using a different root certainly for betas - or possibly even a different root per version?

## compiler plugin
@emillon - updating working on having an executable which can run a command, track and update the changes. This allows the original aim of being able to update the compiler in-place, but it's not clear how it'll integrate with the rest of the plugin.

## opam 2.1 status

@avsm - move opam-installer to a separate package in a separate repo (i.e. like opam-file-format). Going to remove opam-installer from the container images as our own binary installer doesnt use it anyway.

@dra27 - it depends on opam-format, so it makes less sense to move it to a separate repo unless it's rewritten.

For now, simply not build opam-installer by default - so released packages are the opam binary only.

alpha -> beta status (the github project is all uptodate):
- Sandboxing
- opam-file-format release
- switch invariants fixes
- opam CLI versioning

Can release alpha3 this afternoon.  No announcement needed, it is primarily for the opam-tools plugin to be able to use the 0install-solver.

## Platform slides

opam 2.2 - largely based on @dra27 Windows presentation, as we agreed that the features generalise really well.  Most of the talk will be about the opam 2.1 advances anyway, but we'll do a roadmap for the first time this year.