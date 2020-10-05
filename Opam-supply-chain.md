**DRAFT**

## Default configuration

Here is the default supply chain for opam:

1. The opam client needs to know the package universe and the individual package contents. To do so it trusts https://opam.ocaml.org to get:
    - opam’s metadata index: https://opam.ocaml.org/index.tar.gz associates package versions to archives names
    - opam’s archive cache https://opam.ocaml.org/cache/<hash algorithm>/<hash> contains the package contents

2. The metadata index contains the metadata from the metadata repository: https://github.com/ocaml/opam-repository  (using `opam admin` and scripts in https://github.com/ocaml/opam.ocaml.org)

3. The metadata repository is maintained by the team of opam-repository gatekeepers. They inspect package metadata following a [comprehensive checklist](https://github.com/ocaml/opam-repository/wiki/PR-checks) -- which is partly automated -- and discuss with library authors who submit packages.

4. The archive cache is populated by reading the metadata repository and downloading contents from the upstream archive mirrors (e.g. either GitHub release artefact or self-hosted archives) specified by library authors.

So right now, when you install a package with opam, you need to trust:  TLS, opam.ocaml.org infrastructure, the GitHub infrastructure, ocaml/opam-repository gatekeepers,  the library authors.

_Note: the archive hashes do not really matter in this scheme: altering the metadata is allowed and will just trigger a recompilation on the client_

Indeed, if an attacker targets the metadata index, they can alter the hash, and either populate the cache with their new hash (index and cache are on the same host at the moment), or just alter the URL as well.
Attacking just the cache, or the source tarballs infrastructure, on the other hand, should have no effect (granted the hashes are strong enough) since those are double-checked client-side.

## Non-default behaviours

If you start getting package metadata and tarballs from different sources (either by using the Git remote directly (as the CI does) or by setting your own custom cache) then things are more complicated. Note that this can also happen if the cache server is down or unreachable for some reason.

To get a property such as "every client verifiably gets the same tarballs". this is what the go module system does (https://www.youtube.com/watch?v=KqTySYYhPUE, https://proxy.golang.org/) and doing so does not require any signing. The opam client already verify all the signatures, so it means that we need to add stronger hashes to the opam repository.

To get a property such as "every client get the tarballs published from library authors and get metadata edited by authors and gatekeepers" we  need a stronger infrastructure based on TUF / in-toto that CONEX will eventually deliver. 