Present: @altgr @samoht @rjbou @avsm @dra27 @emillon

Goal of first security meeting on Oct 9th is:

- hooks as a role
- timelines for tools
- anything needed in 2.2
- CI needs?

Notes:

- etienne/samoht many different models of security 
- it is that every client gets the same binary and archive
- emillon: work on conex has been done but not deployed due to ci
- avsm: needs CI infrastructure via ocurrent
- altgr: conex adds as little friction as possible by design but we need the tooling like in opam-publish
- dra: check is to make sure package doesnt break the repository

- we should invite kate/mseri/talex5 after this first meeting to discuss the impact on the opam repo ecosystem and CI
- output is integration roadmap, and impact on opam ecosystem

- avsm: can we push opam admin add-hashes?
- altgr: hashes are all checked and first one is key
- avsm might slow down the full repo calculation on 32 bit due to sha256, need to sanity test a rPi3

- bug hunting  - need a morning reserved for a bug sweep. (2nd October).

New calendar:

- opam-bin/conex/orb - @rjbou to invite for Oct 9th.
  - security and reproducible builds 
  - uses opam hooks, so we could unblock development in opam 2.2 without disrupting client roadmap
  - Confirmed attendees: *Fabrice Lefessant* (opam-bin) *Hannes Menhert* (conex/orb)

- opam2nix/debian/rpm (proposed Oct 23rd)
  - @rjbou knows some guix maintainers as well, who might be interested.
  - Confirmed attendees: *Tim Cuthbertson* (nix/opam maintainer) , Patrick Ferris 
  - Invite jonludlam , stephane glondeau, mehdi d
  - timezone problem: GMT+10 / GMT-4 / GMT+1
  - future meeting with *Julien Lepiller* (guix/opam maintainer) as in NYC timezone

- persons who manage the coq-opam-repository, (proposed Nov 6th)
  - @rjbou knows the right people
  - invite opam-repo maintainers too
  - to invite: emilio 
  - Confirmed attendees: *Guillaume Claret* (Coq opam repo maintainer) *Ralf Jung* (iris CI maintainer) *Kate Deplaix* (opam repo maintainer)

- opam repo testing and handling and bulk builds - plan December
  - review current testing strategies and glue them together
  - armael - marracheck
  - kate/mseri - maintainers
  - talex5 - ocurrent, 0install-solver
  - magnus - ocurrent
  - @rjbou: Guillaume Claret & Ralf Jung could be interested, both CI people

- docs.ocaml.org
  - @jonludlam is making progress on the model rewrite
  - Thomas Blanc also has bits of glue and is sharing this work with Jon
  - will find a slot in an opam-dev meeting for this rather than opam-dev, with us attending.

- esy/drom (@Altgr to invite, Date TBD)
  - alternative opam clients
  - invite @andreypopp and Fabrice
  - also invite talex5 to discuss 0install. 

- We need to pull this calendar out onto the opam wiki separately from these meeting notes