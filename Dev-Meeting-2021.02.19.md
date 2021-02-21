Present: @avsm (notes), @kit-ty-kate, @rjbou

- all focus on rc next week -- looking at blockers.

- start pushing out stuff to 2.1.1 milestone as we need to cut the RC.
- https://github.com/ocaml/opam/pull/4542 is going to go in shortly.
- https://github.com/ocaml/opam/pull/4311 is a bad performance regression, but we could punt this to 2.1.1 if we dont get a fix in time.
- https://github.com/ocaml/opam/pull/4514 needs a decision on which variables we should take.  Pushing out to 2.1.1
- https://github.com/ocaml/opam/issues/4321
  - cant design a confirm-level feature in time for 2.1.0 - defer to 2.2.0 and a design spec
  - rename the cli option to explicitly note that it is dangerous, so it doesnt show up in tutorials etc: opam install --yes --unsafe-depext-yes
- Minimum OCaml version for 2.x
  - bump to 4.06 as the minimum version for the 2.x series
  - we have bootstrap from a C compiler for any distros that are < 4.06 and not upgrading. 

