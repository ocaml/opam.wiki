Present: @avsm @rjbou @altgr @samoht

- @dra27's opam cli spec and PR are now up, and look good. @Altgr and @rjbou will review this week to get it into 2.1 beta
- @avsm reports that the OCaml Workshop platform talk is recorded, and reflects the roadmap discussions on the earlier dev meetings for the 2.2 roadmap

## semantic versioning

Looking forward, @avsm wonders how we can progress the semantic versioning discussion and figure out what to do about upper bounds.

@altgr we have a spec to add lower and upper bounds; it uses existing opam-file-format and only works at the lower solver levels.

@avsm would it work if we just bounded on the major version number?

@samoht don't think so, as he is not convinced by semver, due to the module type problem - any module exposed could be used by someone else.

@altgr: thats why having an operator which leaves the possibility of using it is a good middle ground.  no real blocker, but we risk confusion if we diverge from debian's definition of semver.

### pin depends slowness

@rjbou to look at pin-depends for 2.1:
- perf is slow, can be parallelised
- https://github.com/ocamllabs/duniverse/pull/110 shows lock file problems
- there is an issue opened by @NathanReb on opam about this now.

### syntax evolution

@avsm Post 2.1, we need to start to think about how to work towards a common syntax library with dune and ocamlformat, while maintaining back compat.

@altgr opam uses the basic ast parser and then a higher level parser, so this could work at the lower level.

@samoht when you write formula the version constraints are difficult to transform, and also we need a new quoting mechanism. 

@avsm similar to dune which uses :var for quoting bare vars.

This seems like a difficult problem with unclear rewards at this time. Will probably defer till after the 2.2 "windows" release.

### 2.1 beta

- No particular blockers; the project is uptodate thanks to @rjbou
- @altgr has generated new project keys for the release, will share securely with rest of dev team.