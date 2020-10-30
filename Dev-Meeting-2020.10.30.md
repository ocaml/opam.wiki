# Agenda

- Specs
  * @dra27 opened https://github.com/ocaml/opam/issues/4394 to track lexer change. Is this worth implementing before opam-file-format 2.1.1 is released?
  * @AltGr - has there been a chance to look into a prototype plugin for downgrading opam files?
- opam 2.1 beta3: release status
- Other things
  * Testsuite improvements
  * Package explosion experiment
- Old issue sweep: see if we can get below 270 today!

# opam-dev meeting 30-Oct-2020

@dra27 - should we include the changes to enforce `opam-version`: opam-file-format 2.1.1 to include change. @rjbou - would prefer a single release with just the endpos change.

@AltGr not had a chance to look into the prototype for downgrading opam files - will see in a fortnight.

## opam 2.1~beta3

@rjbou - CLI versioning PR ready for revised version of CLI versioning PR. Everything else still blocked on that.

@dra27 - https://github.com/ocaml/opam/issues/4408 suggests that beta2 is reporting as beta3. If that's definitely correct, let's bump to beta4 to avoid confusion. @emillon - is the release procedure documented? @AltGr - scripts are in release/ and doc in doc/release @emillon/@samoht - looks like some of the post-release steps want updating. 

@rjbou - beta2 was mis-tagged (it's tagged the version bumping commit, not the one before). @dra27 - so next one will be beta4.

## Other things

### Testsuite

@AltGr - `Makefile` tests have been completed upgraded to Dune cram tests. We don't get the nice coloured output, but having the changes with the code changes is of course much superior.

@dra27 - might be an idea to get opam-rt working as a submodule and the tests activated through Dune. Not urgent, but will almost certainly improve Windows story too (since opam-rt doesn't work on Windows).

### Package explosion experiment

_@dra27 struggled both to take notes and take part, so this is sketchy instead with a summary!_

@AltGr - took @kit-ty-kate's experiment from July a bit further. Downside is security - at the moment ocaml-base-compiler is guaranteed to be a variant-free version. There's a problem with this, for example, if something pulls in a new package and the UI is not as clear for when that pulls in.

@emillon - is this more a UI issue, for example a warning that the compiler is changing. 

...

Problem is being able to lock the switch so that nothing can change it. @AltGr - idea of only-* packages.

@emillon - how about keeping ocaml-variants and putting all this in a new compiler package completely. So you opt in completely.

Conclusions:

- `ocaml-base-compiler` should remain a "vanilla" compiler
- Introducing a new package (e.g. `ocaml-configurable-compiler`) breaks the ability in opam 2.0 to say `opam switch create 4.11.1` (this is already brittle w.r.t. system compilers, but this would make it systematically impossible).
- Slightly nervous that the increased power of being able effectively to depend on compiler options might have unexpected consequences. 

@dra27 - possibly do this for 4.12 only? @dra27 to liaise with @Octachron about this plan.

So the plan:
- Have `ocaml-options-*` packages for each of the available options (`flambda`, `32bit`, `afl`, etc.)
- **Generate** `ocaml-options-only-*` packages for each combination. `ocaml-options-only-foo-bar` depends on `ocaml-options-foo` and `ocaml-options-bar` and conflicts all the other `ocaml-options-*` packages. i.e. we have the combinatorial explosion, but it doesn't need updating with each version and the packages are definitely mechanically generated.
- Do this scheme for the 4.12.0 alpha/beta/rc releases (with an announcement) if upstream is happy and then if the experiment looks to have worked, backport to old ocaml-variants packages after 4.12 is released.  

### Community meetings

@rjbou noted that only next week's has a date! guix meeting is up in the air as to whether necessary. Propose that having one of these every other week is working quite well.

Propose opam repo testing meeting on 20/11/2020 and esy/drom on 4/12/2020.

@dra27 to liaise with @avsm over the odoc meeting.
