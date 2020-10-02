**DRAFT**

## Default configuration

Here is the default supply chain for opam:

1. The opam client needs to know the package universe and the individual package contents. To do so it trusts https://opam.ocaml.org to get:
    - opam’s metadata index: https://opam.ocaml.org/index.tar.gz associates package versions to archives names
    - opam’s archive cache https://opam.ocaml.org/cache/<hash algorithm>/<hash> contains the package contents

2. The metadata index contains the metadata from the metadata repository: https://github.com/ocaml/opam-repository  (using `opam-admin` or scripts in https://github.com/ocaml/opam.ocaml.org)

3. The metadata repository is maintained by the team of opam-repository gatekeepers. They inspect package metadata following a [comprehensive checklist](https://github.com/ocaml/opam-repository/wiki/PR-checks) -- which is partly automated -- and discuss with library authors who submit packages.

4. The archive cache is populated by reading the metadata repository and downloading contents from the upstream archive mirrors (e.g. either GitHub release artefact or self-hosted archives) specified by library authors.

So right now, when you install a package with opam, you need to trust:  TLS, opam.ocaml.org infrastructure, the GitHub infrastructure, ocaml/opam-repository gatekeepers,  the library authors.

_Note: the archive hashes are not used anywhere in this scheme: they are just used by opam client to detect whenever a package has changed and trigger recompilation._

Indeed, if an attacker targets the archive cache, as the metadata index is on the same machine they can also be targeted. If an attacker targets the the tarballs infrastructure, it won’t have any effect as they are cached. If an attacker targets opam-repository metadata, both metadata and tarballs are compromised as metadata list the source of tarballs.

## Non-default behaviours

If you start getting package metadata and tarballs from different sources (her by using the Git remote directly (as the CI does) or by setting your own custom cache, then things are more complicated.

To get a property such as "every client verifiably gets the same tarballs". this is what the go module system does (https://www.youtube.com/watch?v=KqTySYYhPUE, https://proxy.golang.org/) and doing so does not require any signing. The opam client already verify all the signatures, so it means that we need to add stronger hashes to the opam repository.

To get a property such as "every client get the tarballs published from library authors and get metadata edited by authors and gatekeepers" we  need a stronger infrastructure based on TUF / in-toto that CONEX will eventually deliver. 