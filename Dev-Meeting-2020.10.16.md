# Agenda

- New(ish) specs
  * opam file versioning spec ([[Spec-for-opam-file-versioning]])
- opam 2.1 beta3: status
  * PR blockers:
     + #4385 - blocked on @dra27 review
     + #4071 - `--download-only` flag (@Armael) - for beta3?
     + #4376 - using dune to run reftests (definitely in beta3 milestone) - for beta3?
     + #4387 - placing opam file for the package in the build directory (@lefessan) - for beta3?
     + #4388 - `post-install-commands` modifying installed files - ready to go?
     + #4391, #4302, #4298 - @rjbou PRs
     + #4379, #4369 - @AltGr PRs
  * Issues marked for milestone: see https://github.com/ocaml/opam/issues?q=is%3Aissue+is%3Aopen+milestone%3A2.1.0%7Ebeta3
- Old issue sweep
  * List from @dra27 for possible closure:
      - https://github.com/ocaml/opam/issues/733
      - https://github.com/ocaml/opam/issues/1734
      - https://github.com/ocaml/opam/issues/2430
      - https://github.com/ocaml/opam/issues/2431
      - https://github.com/ocaml/opam/issues/2451
      - https://github.com/ocaml/opam/issues/2705
      - https://github.com/ocaml/opam/issues/2984
      - https://github.com/ocaml/opam/issues/2995
  * Some time today going through some of the older issues!

# Minutes

Present: @samoht, @dra27, @rjbou, @AltGr, @emillon

## opam file versioning plugin

@dra27 introduced the spec.

@emillon - good to avoid the mass updates (pain with opam 2.0). Potential problem with versioning bug fixes.

@AltGr - for 1.2.2 -> 2.0 upgrade we did this with repository rewriting (which meant you couldn't use the Git remotes). The plug-in approach mitigates this.

@dra27 - can the redirection be based on revision number? @AltGr - think so.

@dra27 - we'd previously mentioned including the repo file in Git remotes to allow for caching. @AltGr - actually the redirect field is the bit specifically ignored. Could consider the possibility of the default branch being 2.0-compatible and using a > constraint to redirect newer clients.

@samoht - 2.1 could have a better field to display a better version error. At present, the "message" is a hack in the available where you put a-package-which-says-you-need-to-upgrade! @AltGr - it's late in the process in the to do something which would alter the format. @AltGr - perhaps best rewrite is `available: opam-version > 2.1`, etc. since then the message is quite clear.

@AltGr - plugin needs to be something opam knows about. If using the Coq repo, for example, you wouldn't have access to the main plugin.

@samoht - is there a halfway where this could be done without alteration to opam at this stage? e.g. with a normal plugin you have to use manually? @dra27 - not sure that you can hook it in the correct place at the moment, e.g. for `opam-update`. @rjbou - some work at the moment for wrapping around opam.

@AltGr - @lefessan having similar issue for opam-bin wanting to rewrite opam files before they're installed. @dra27 - could we be looking at an additional hook?

@dra27 - this will also need some care with Connex. @AltGr - it should be fine because Connex is called to verify the repository _before_ all other processing takes place. @AltGr - a simple approach could be to have a special plugin which is called automatically by opam to be called whenever an opam-version it doesn't understand is encountered. @AltGr - could experiment with this. @dra27 - need to consider whether updating the lexer to enforce `opam-version` being the first line. This is worth having in 2.1?

Actions:
 - Lexer/parser updated for 2.1 to ensure that `opam-version` is the first line for opam-version > 2.0 (@dra27 will open issue)
 - @AltGr look into the PR for a simple plugin called on-the-fly and then a decision can be taken on whether it's 2.1 or 2.2

## opam 2.1 beta 3 status

- #4036/#4071 and #4355/#4379 are both blocked on #4385 but are ready to go.
- #4376 - nice to have. @emillon - views on further tests using Dune? @dra27 - existing tests are only written in `make` since it's older than Jbuilder/Dune. If ready, then it can go in (completely safe, as it's testsuite) otherwise no problem to bump to next milestone.
- #4387 + #4388 - #4388 is ready to go; #4387 is ready to go, although it would be better to have a variable for where the opam file is written - @rjbou happy to look at this next week
- #4298 + #4302 are both queued and ready pending opam-file-format (which needs https://github.com/ocaml/opam-file-format/pull/24) and opam-file-format release
- #4332/#4250/#4369 - @AltGr reasonably confident that it's ready in that it shouldn't introduce new bugs. There are some hidden environment variables which can control the solver which aren't documented, but this should be OK - they allow a certain level of debugging to be possible if there are issues. This should be fine for beta3
- #4315 - @rjbou on this one; partial fix expected for beta3
- #4323 - slight (necessary) bikeshedding on exact name, but fundamentally blocked on the CLI versioning infrastructure
- #4321 - similarly blocked
- #4320 - 2.1 features look fine; can be removed from milestone (the issue as a template might want to move to the wiki for future plugins moving in opam)

Possible readiness for beta3 end of October / early November. Review the items in the 2.1 project which aren't in the beta3 milestone and decide which ones to address, but aim would be for a relatively swift transition to releaser candidate.

## Old issue sweep

- Handful of old issues gone thorough in the last 20 mins or so. @dra27 to action a few further closes with a message.
- @dra27 will create a project to house "Contribution of this welcome, but it won't ever be implemented otherwise" issues.
- This is possibly a better way of doing this than having a dedicated meeting to issues - using the last 20 mins or so to sweep a few at a time, and we'll keep chipping away!