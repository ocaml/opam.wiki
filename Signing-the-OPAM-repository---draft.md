# Signing the OPAM repository (draft)

Like [Python's pip][python-tuf], [Ruby's gems][ruby-tuf] or more recently
[Haskell's hackage][haskell-tuf], we are going to implement a flavour of The
Upgrade Framework ([TUF][tuf]). This is good because:

- it has been designed by people who [know the stuff][thandy] much better than
  us
- it is built upon a threat model including many kinds of attacks, and there are
  some non-obvious ones
- it has been thoroughly reviewed
- following it may help us avoid a lot of mistakes
- having a compatible implementation will provide us with
  [existing tests][tuf-tests]

Importantly, it doesn't enforce any specific cryptography, allowing us to go
with what we have [at the moment][nocrypto] in native OCaml, and evolve later,
_e.g._ by allowing ed25519.

Note that TUF specifies the signing hierarchy and the format to deliver and
check signatures, but allows a lot of flexibility in how the original files are
signed: we can have packages automatically signed on the official repository, or
individually signed by developers. Or indeed allow both, depending on the
package.

Below, we tried to explain the specifics of our implementation, and mostly the
user and maintainer-visible changes. It should be understandable without prior
knowledge of TUF, but doesn't detail the implementation, download backend or
file formats -- check out the [TUF specification][tuf-spec] for those.

## Trust chain

### Root keys

The root of trust is stored in a set of root keys. In the case of the official
OPAM OCaml repository (http://opam.ocaml.org), the public keys are to be stored
in the OPAM source, allowing it to validate the whole trust chain. The private
keys will be held by the OPAM and repository maintainers, and stored securely
offline, preferably on unplugged storage: they are only needed originally to
sign the other keys.

Using several keys and a quorum has some benefits:

- the compromise of a number of root keys less than the quorum is harmless
- it allows to safely revoke and replace a key, even if it was lost

The added cost is very little, since these keys are not often used (only when
keys are going to expire, were compromised or in the event new top-level target
keys need to be added).

The initial root keys could be distributed as such:
- Louis Gesbert, OPAM maintainer, OCamlPro
- Anil Madhavapeddy, main repository maintainer, OCaml Labs
- Thomas Gazagnaire, main repository maintainer, OCaml Labs
- Grégoire Henry, OCamlPro safekeeper

### Target keys

These hold the most important role, as they control the signing of the metadata
on the repository, which is the final objective. They are held by the repository
maintainers, and directly signed by the root keys. However, rather than using
them directly, we will mostly use them to _delegate_ the signing of packages to
more specific keys -- as such, they should also be stored securely, preferably
passphrase-protected on the repository maintainers' personal computers. It is
also possible for the package maintainers to use them directly to sign a
package, _e.g._ if a fix is needed and the package's maintainer unavailable
quickly enough.

### Delegated developer keys

These are target keys held by individual package maintainers. To avoid as much
as possible adding tedious steps to submitting or updating OPAM packages, we
propose to make it almost transparent through the use of the `opam-publish`
tool, that already gathers the metadata and fills pull-requests to the main
repository's git.

* The first time a developer runs `opam-publish submit`, a developer key is
  generated, and stored locally, unencrypted. This avoids most overhead for
  package maintainers, and the repository maintainers can easily revoke the key
  if compromised.
* Upon `opam-publish submit`, the package is signed using the key, and the
  signature is included in the submission.
* If the publisher's key isn't registered for this package, `opam-publish`
  generates an authorship request: the key and the target delegation for this
  package is added to the repository (without the required signatures yet, of
  course). This may be included in the same pull-request.

When such PRs are merged, we will have unsigned delegations on the repository,
which makes them invalid as is. Therefore, before serving over HTTP, a bot with
an `unauthentified` target key will check for such delegations and automatically
sign them: it should take care of

- fetching the repository data from git
- check for such delegations, verify that they don't interfere with authentified
  delegations (or previous unauthentified ones ?), and sign them
- provide the signatures back to the main repository host (or even to git ?)

It would be cool and provide good isolation to do have this done by a Mirage
unikernel :)

To give more trust to an author, one of the repository maintainers will have to
sign directly for it using one of the main target keys. To make sure automatic
signing doesn't interfere, delegation for this package is then explicitely
removed from the scope of the `unauthentified` key.

> TODO: TUF currently doesn't describe a way to _exclude_ paths from a
> delegation. There are some plans for handling overlapping delegations, which
> could do the trick instead, but it's not very precise yet. Delegating
> explicitely to all unauthentified packages isn't possible because we need to
> be able to add new ones. See [the TUF specification][tuf-spec-priorities].
> Following their first suggestion, ordering delegations and putting
> `unauthentified` last could do the trick.

Therefore, an attacker who would manage to compromise the `unauthentified` key
could create new packages and modify unauthentified ones, but wouldn't be able
to modify any existing package with a verified author -- this doesn't change
from what would happen with a bot that directly signs for packages. The point of
this procedure is that it allows the maintainers to easily promote authors to
the verified set, and that (supposing the unauthentified key stays safe) you
can't tamper with a package someone has already claimed ownership of, without a
manual operation from the repository maintainers.

Note that even without compromising the `unauthentified` key, one could take
advangate of the delegation bot, to a similar effect: the data on our hosted
repository takes its source from github, which servers sit accross the web -- we
need to examine the scenario where an attacker MITMs between the two. We'll also
need to secure the way we fetch from github as much as possible (use ssh rather
than http, hardcode github's public keys ? Hardcode its https certificate on our
server ? Forbid forced git updates and only allow a certain form of patches on
the authorship delegation metadata ?)

The idea is that active and widely used packages will have verified maintainers
quickly, so most installations that don't use brand new or more obscure packages
(_i.e._ most installations) will be safe even in case of compromise of the
online `unauthentified` key.

### Delegated automatic target keys

We'll need to start somewhere, and the current repository isn't signed. This
shouldn't be too problematic: we can delegate current packages to an
`initial-unauthentified` key and batch sign them as a start.

Since we provide automatic addition of new (unauthentified) developer keys, this
shouldn't be needed, but in the case we want to still allow submission of
unsigned packages, we'll need a mechanism to automatically sign them
(guaranteeing at least consistency, if not authorship).

This could be done by one or more online keys, held by a signing bot that will
be responsible for fetching the repository, signing, and pushing back. This is
close to the work of the `unauthentified` delegation-signing bot and could also
be done by a unikernel.

### Snapshot key

It is also important to guarantee the consistency of metadata, to avoid _e.g._
mix-and-match attacks, or keeping a key revocation from the knowledge of a
client. After each update, before being published on the HTTP server, the sizes
and hashes of all TUF metadata files are gathered in a `snapshot` file, that is
then signed by the `snapshot` key. This also allows the client to download only
new or changed TUF files.

This doesn't include hashes of final, package files: those are in the target
files which sign for them.

This could be integrated into opam-admin, or possibly also into a separate
unikernel holding the `snapshot` key.

### Timestamp key

This final key signs a `timestamp` file that only contains the size and hash of
the `snapshot` file, together with the current timestamp. This is re-generated
frequently, even when there are no changes in the repository: it allows clients
to have the guarantee they got up-to-date metadata. This is the first file
downloaded by the client and also avoids re-downloading the `snapshot` file when
there were no changes. Actually, if this is done on the same host, we can
probably simplify and use the same key for snapshots and timestamps (as they
suggest in the [hackage TUF proposal][haskell-tuf].

This file protects against attacks that would provide a stale mirror to users,
containing either older, vulnerable versions of software, or worse, compromised
keys that have since been revoked. Note that it's not strictly needed to protect
against roll-back attacks, as all signed files also include a strictly
increasing version number. The client should be configured with a maximum age
for this file (_e.g._ two days or so).

## Signing packages

Currently, an "OPAM package" consists of:
- an `opam` file
- a `descr` file
- a `url` file, containing the upstream archive URL and MD5 checksum
- optionally, some files to be copied over the source in a `files` subdirectory

We will be adding a `checksum` file, containing the size and checksums of
`opam`, `descr`, `url` and any file in `files/`, as well as of the upstream
archive. This file will follow the OPAM syntax standard (while TUF files are
commonly in JSON), and indeed supersedes the checksums in `url`, which could be
removed. Several checksum algorithms should be supported, and the checksums
tagged, so that it can be easily extended.

This file is the hinge between TUF and OPAM metadata: it is the only file that
will be hashed and signed within TUF, and from there on it will be used by OPAM
to direct and verify downloads. We could have TUF hash for all OPAM files
directly without change ; however, the package archive isn't held with the
package data, so it would still be up to OPAM to secure its download.

> TODO: other good reasons to have checksum files and not hash directly from TUF
> ? Store this data visibly on the main /packages/ part of the git ? encourage
> maintainers to verify hashes by making it easier ?

In all the above, "signing a package" should be understood as "signing the
checksum file". The downloads should be done with the same precautions as the
downloads done within TUF scope, _i.e._ stop downloading if going above the
expected size, and don't perform any operation on the file before checking the
size and signature.

The compiler definitions don't escape signing, and should have similar checksum
files including their `.comp`, their `.descr`, the upstream compiler sources and
any upstream patches. All the above on package signing applies in the same way
to compiler signing. Note that this forbids "latest upstream" descriptions like
`4.03.0+trunk` that targets `https://github.com/ocaml/ocaml/tarball/trunk`.

## Work and changes involved

### OPAM

Rewrite the default HTTP repository synchronisation module, implementing a TUF
client, with key management and secure downloads / synchronisation. This should
be fully transparent, except in the cases of errors of course.

Include the public root keys for the default repository, and implement
management of updated keys in `~/.opam/repo`. Key management is
repository-specific, adding a new signed repository should imply giving a public
root key ?

Handle the new formats for checksums and non-repackaged archives.

Allow a per-repository security threshold (_e.g._ allow all, allow only signed
packages, allow only developer-signed packages). It should be easy but explicit
to add a local network, unsigned repository. Backends other than HTTP won't be
signed anyway (git, local, rsync...).

### opam-publish

Generate keys, handle locally stored keys, generate `checksum` files, handle
signing and submitting signatures.

Submit new public keys and authorship requests.

Manage local keys.

### opam-admin

The role of the current opam-admin should probably be limited to fetching
archives. Building the digests is part of the TUF mechanism.

Don't repackage archives anymore (`pkg+opam.tar.gz` files).

Most signing procedures will be done by independent modules, that should be
available from opam-admin for easy testing and manual management, but are
preferably run from stand-alone tools or unikernels.

### Additional tools

#### Signing bots

We'll need a common mechanism to fetch the repository, add stuff to it, and
submit it back to the main repository server. There are three distinct automated
signing roles, with different keys -- although the last two could be merged:

- Delegation to unauthentified maintainers
- Snapshot signing
- Timestamp signing

Each depends on the results from the previous one.

If we go the unikernel route, we could imagine:
- fetching from github to an internal git repository (periodically, or when
  notified of changes)
- notify the delegation bot, which fetches from the internal repository, updates
  its signatures and pushes back to a specific branch
- notify the snapshot bot from the internal git repo (through a git hook ?) and
  have it proceed in a similar way
- notify the timestamp bot to sign the snapshot file, still on the same branch.
- once it's timestamped, the updated repository may be pushed to the
  public-facing, https host, which swaps the whole served directory at once.

If this is done periodically, when there are no changes, delegation and snapshot
bots can be skipped, but timestamp still needs to run. If it's done on pushes,
timestamp needs to be re-run after a short idle time (10 minutes to 1 hour ?).
It may be simpler to do the timestamps directly on the http host, on changes and
periodically (only the timestamp file needs to be swapped in the latter case,
not the whole repository hierarchy).

It could be a good idea to only run the delegation bot less frequently, _e.g._
once per day, if that improves security.

> TODO: swapping the repository directory doesn't ensure clients aren't in the
> middle of updating at that point. They can start over in case of
> inconsistencies, but if updates are too frequent this may become a problem.
> Serving a global, tarred index (see below) provides a partial solution ; TUF
> otherwise proposes to serve files prefixed with their hashes, and add the new
> files while keeping the old ones, garbage collecting now and then: clients
> always know the hash they are looking for, except for the initial
> `timestamp.json` download, so that is fine. Such a mechanism could be added
> afterwards, if we keep a non-prefixed file (or symlink) for the latest
> version. My feeling is that this should be handled at the server level though.

## Some more detailed scenarios

### File layout

All TUF metadata files would reside in a `/tuf` directory at the root of the
repository (alongside `/compilers` and `/packages`):

> TODO: the "tuf" name may not be self-explanatory for people not knowing about
> TUF and looking for the first time at the repo.

```
repository root /
|--packages/
|  |--pkgname/
|  |  |--pkgname.version1
|  |  `--pkgname.version2 ...
|  `--pkgname2/ ...
|--compilers/
|  |--version/
|  |  `--version+patch/ ...
|  `--version2/ ...
`--tuf/
   |--root.json
   |--targets.json
   |--snapshot.json
   |--timestamp.json
   `--targets/
      |--initial_unauthentified.json
      |--verified_author1.json
      |--verified_author2.json ...
      |--unauthentified.json
      `--unauthentified/
         |--unverified_author.json
         `--unverified_author2.json ...
```

The targets files (`/tuf/targets.json`, and any json file delegated to and
sitting below `/tuf/targets`) contain a list of files with their sizes and
hashes, as well as the "roles" they delegate to, with their keys and their
scope. _E.g._ `/tuf/targets.json`, which is signed by the main targets keys,
delegates package `pkgname` (_i.e._ directory `/packages/pkgname`) to the
`verified_author1` role. It also contains (and signs for) the public key(s) for
`verified_author1`. Then `/tuf/targets/verified_author.json` may contain the
hash and sizes of the checksum files in `/packages/pkgname/pkgname.*/`, and is
itself signed by `verified_author1`. This author could even further delegate to
roles with json files at `/tuf/targets/verified_author1/`.

The chain of delegations must be checked up to the main `targets.json` file
whenever checking the signature for a file.

### `opam init` and `update` scenario

On `init`, the client would first fetch the `/tuf/root.json` file, check its
signature against its built-in root public keys (or user-supplied, for
non-official repositories), and register the keys it contains -- including new
root keys, and implicitely _revoking_ keys that wouldn't appear in `root.json`,
including root keys (the file may therefore need to be signed by a key it
revokes, there is no issue with that).

On subsequent updates:
 1. `timestamp.json` is downloaded. We don't know the size but it must be fairly
    small so we put an upper bound on the download (there are attacks that feed
    an infinite stream of data to the client, stalling and possibly filling the
    disk and causing problems. Same applies for the initial download of
    `root.json`). If it's older than a threshold, abort (someone is stalling
    updates!)
 2. The timestamp file informs us whether `snapshot.json` has changed.
    Re-download it if necessary, check its signature against the known snapshot
    key.
 3. If `root.json` has changed, download and verify it, update the main keys,
    and start over.
 4. Download and verify all new or changed files according to `snapshot.json`.
    These should usually be mostly targets and delegated targets files.
 5. Download and verify all checksum files which have changed checksum.
 6. Download and verify all package files (except archives)

Then we have a fully trusted image of the repository on disk. When later a
package archive is needed, we use the same secured download procedure, knowing
its size and signed hash -- whether we download it from the OPAM mirror or from
its upstream.

> TODO: this can be a lot of files to download. We will absolutely need to not
> reopen the connection for each -- at the moment each download is a separate
> call to `curl` or `wget` -- but will that be enough ? TUF seems to be intended
> for partial downloads (only download package `foo`'s data when it's needed)
> while we always require a whole image of the repository locally. They
> provision for `custom` fields in target files, that can be used to direct
> decisions for downloads, but we don't want to include the full OPAM metadata
> within there. I don't see at the moment another way to limit the number of
> files to download without breaking security -- like the index.tar.gz we have
> at the moment, containing the whole contents of `/packages/` and
> `/compilers/`, and that is used as soon as the number of changed files goes
> above a threshold. Maybe an index file signed by `snapshot` that is first
> downloaded, then double-checked for each individual package ?
>
> In the [hackage proposal][haskell-tuf], they mention adding the
> `snapshot.json` and further files to their already existing index tarball, and
> have the `timestamp.json` file sign for the index instead of for
> `snapshot.json`. This way, the client downloads `timestamp.json`, then
> synchronises the whole index, then goes on with verifying hashes and
> signatures within there (if I understand correctly, they are quite terse about
> it). This exposes `untar` to an attacker holding the `timestamp` key, but
> could otherwise fit well within our setup. By having `timestamp` sign for both
> the index and the snapshot file, both paths could also be made available to
> the clients.


[tuf]: http://theupdateframework.com/
[python-tuf]: http://www.python.org/dev/peps/pep-0458/
[ruby-tuf]: https://corner.squareup.com/2013/12/securing-rubygems-with-tuf-part-1.html
[haskell-tuf]: http://www.well-typed.com/blog/2015/04/improving-hackage-security/
[thandy]: http://google-opensource.blogspot.jp/2009/03/thandy-secure-update-for-tor.html
[nocrypto]: http://opam.ocaml.org/packages/nocrypto/nocrypto.0.3.1/
[tuf-tests]: https://github.com/theupdateframework/tuf/tree/develop/tests
[tuf-spec]: https://raw.githubusercontent.com/theupdateframework/tuf/develop/docs/tuf-spec.txt
[tuf-spec-priorities]: https://github.com/theupdateframework/tuf/blob/e034be2687fa4eacc6c05ffff8a0d8a387eb3d20/docs/tuf-spec.txt#L632
