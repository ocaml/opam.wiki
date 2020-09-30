Present @dra27 @emillon @avsm @altgr @rjbou @samoht

A morning of calendaring. Since we're over the opam 2.1 beta hump, this is a good time to plan out the community meetings we need to ensure we hear from all the contributors.  Here are some meetings and proposed dates (subject of course to the various invitees being interested and available).


- opam-bin/conex/orb - @rjbou to invite for Oct 9th.
  - security and reproducible builds 
  - uses opam hooks, so we could unblock development in opam 2.2 without disrupting client roadmap
  - Confirmed attendees: *Fabrice Lefessant* (opam-bin) *Hannes Menhert* (conex/orb)

- opam repo testing and handling and bulk builds
  - review current testing strategies and glue them together
  - armael - marracheck
  - kate/mseri - maintainers
  - talex5 - ocurrent, 0install-solver
  - magnus - ocurrent
  - @rjbou: Guillaume Claret & Ralf Jung could be interested, both CI people

- opam2nix @avsm (proposed Oct 23rd)
  - @rjbou knows some guix maintainers as well, who might be interested.
  - Confirmed attendees: *Tim Cuthbertson* (nix/opam maintainer) *Julien Lepiller* (guix/opam maintainer)
  - timezone problem: GMT+10 / GMT-4 / GMT+1

- persons who manage the coq-opam-repository, (proposed Nov 6th)
  - @rjbou knows the right people
  - invite opam-repo maintainers too
  - Confirmed attendees: *Guillaume Claret* (Coq opam repo maintainer) *Ralf Jung* (iris CI maintainer) *Kate Deplaix* (opam repo maintainer)

- docs.ocaml.org
  - @jonludlam is making progress on the model rewrite
  - Thomas Blanc also has bits of glue and is sharing this work with Jon
  - will find a slot in an opam-dev meeting for this rather than opam-dev, with us attending.

- bug hunting  - need a morning reserved for a bug sweep. (2nd October).

- esy/drom (@Altgr to invite, Date TBD)
  - alternative opam clients
  - invite @andreypopp and Fabrice
  - also invite talex5 to discuss 0install. 

# other discussion

- opam2web
  - everything is very old
  - not using camlp4 but needs a refresh
  - @avsm to have a go at refreshing it for ocaml.org

- add a `repo` archive-mirror by default?
  - when using a git repo the repo file is ignored because we specifically dont want to use redirects
  - can we configure a global archive mirror for opam 2.1 by default
  - @dra27 would be immediately useful if the `repo` file were read in 2.1 so travis will work
  - @altgr action an issue

- md5 deprecation
  - @altgr to do an opam admin to rewrite opam repo
  - @avsm to apply it to opam repo
