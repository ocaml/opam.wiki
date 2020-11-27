## 2.1 beta4

Painful issues for 4.12:
- #4354 - @AltGr fairly sure already patched.
- #4373 - critical for @kit-ty-kate @AltGr working on it.

- opam-file-format 2.1.1 release ready
- @rjbou wants to keep 2.1.1 as strictly the endpos - small collection of features for 2.1.2
- #4427 - @dra27 check the new code and bump to beta5 if necessary 

## 2.0.8 backports
- Work on #4394
- No plan yet for releasing 2.0.8, it's just collecting the work to release 

## New ocaml-variants layout
- ocaml/opam-repository#17541
- Experiment (which can be pulled)
- It's certainly not the ultimate solution, but the UI presented is no worse than the present one (`ocaml-variants.4.12.0+options,ocaml-option-flambda` instead of `ocaml-variants.4.12.0+flambda`, for example)
- If accepted, it may well be that we _don't_ back-port it to older compilers, although @AltGr noted that having "virtual" packages for the old variant switches shouldn't affect the reduced pressure on the solver.
- @AltGr anticipating that the effect on the solver is considerable, as the disjunction of available compilers is much smaller, but not actually got figures yet
- @dra27 noted that `+trunk` will hopefully fold into dev-repo after this (@AltGr noted the UI is still not brilliant for this, as you can't create a switch at pin creation) 

## opam file downgrade plugin
- Not clear when this is going to be worked on in.