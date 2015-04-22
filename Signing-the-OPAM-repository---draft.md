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
e.g. by allowing ed25519.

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

The root of trust is stored in a set of root keys. The public keys are to be
stored in the OPAM source, allowing it to validate the whole trust chain. The
private keys will be held by the OPAM and repository maintainers, and stored
securely offline, preferably on unplugged storage: they are only needed
originally to sign the other keys.

Using several keys and a quorum has some benefits:

- the compromise of a number of root keys less than the quorum is harmless
- it allows to safely revoke and replace a key

The added cost is very little, since these keys are not often used (only when
keys are going to expire, were compromised or in the event new top-level target
keys need to be added).

### Target keys

These hold the most important role, as they control the signing of the metadata
on the repository, which is the final objective. They are held by the repository
maintainers, and directly signed by the root keys. However, rather than using
them directly, we will only use them to _delegate_ the signing of packages to
more specific keys -- as such, they should also be stored securely, preferably
passphrase-protected on the maintainers' personal computers.

### Delegated developer keys

These are target keys held by individual package maintainers. To avoid as much
as possible adding tedious steps to submitting or updating OPAM packages, we
propose to make it almost transparent through the use of the `opam-publish`
tool, that already gathers the metadata and fills pull-requests to the main
repository's git.

* The first time a developer runs `opam-publish submit`, a developer key is
  generated, and stored locally, unencrypted. This really avoids most
  overhead for package maintainers, and the repository maintainers can easily
  revoke the key if compromised.
* Upon `opam-publish submit`, the package is signed using the key, and the
  signature is included in the submission.
* If the publisher's key isn't registered for this package, `opam-publish` generates an
  authorship request: the key and the target delegation for this package is
  added to the repository (without the required signatures yet, of course). This
  may be included in the same pull-request.

When such PRs are merged, we will have unsigned delegations on the repository,
which makes them invalid as is. Therefore, before serving over HTTP, a bot with
an `unauthentified` target key will check for such delegations and automatically
sign them: it should take care of

- fetching the repository data from git
- check for such delegations, verify that they don't interfere with authentified
  delegations, and sign them
- provide the signatures back to the main repository host (or even to git ?)

It would be cool and provide good isolation to do have this done by a Mirage
unikernel :)

To give more trust to an author, one of the repository maintainers will have to
sign its delegation with an offline `authentified` target key. To make sure
automatic signing doesn't interfere, delegation for this package is explicitely
removed from the scope of the `unauthentified` key.

> TODO: TUF currently doesn't describe a way to _exclude_ paths from a
> delegation. There are some plans for handling overlapping delegations, which
> could do the trick instead, but it's not very precise yet. Delegating
> explicitely to all unauthentified packages isn't possible because we need to
> be able to add new ones. See [the TUF specification][tuf-spec-priorities].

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

It is also important to guarantee the consistency of metadata, to avoid e.g.
mix-and-match attacks. After each update, before being published on the HTTP
server, the size and hashes of all other metadata is put in a snapshot file,
which is itself signed by the `snapshot` key. This is also useful as an index,
allowing partial downloads, and thus replaces the `urls.txt` index that
`opam-admin` generates.

This could be integrated into opam-admin, or possibly also into a separate
unikernel holding the `snapshot` key.

### Timestamp key

This final key signs a `timestamp` file that only contains the size and hash of
the `snapshot` file, together with the current timestamp. This is re-generated
frequently, even when there are no changes in the repository: it allows clients
to have the guarantee they got up-to-date metadata. This is the first file
downloaded by the client and also avoids re-downloading the `snapshot` file when
there were no changes.

This file protects against attacks that would provide a stale mirror to users,
containing either older, vulnerable versions of software, or worse, compromised
keys that have since been revoked. Note that it's not needed to protect against
roll-back attacks, as all signed files include a strictly increasing version
number. The client should be configured with a maximum age for this file.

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

In all the above, "signing a package" should be understood as "signing the
checksum file". The downloads should be done with the same precautions as the
downloads done within TUF scope, _i.e._ stop downloading if going above the
expected size, and don't perform any operation on the file before checking the
size and signature.

> TODO: why don't we actually do this within TUF ? Because it should be supplied
> by the user ? Then what about the authorship requests ?

> TODO: do we want to include the url file at all ? It's consistent but seems
> superfluous since we don't care about the origin as long as the file has the
> correct size and checksum.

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

Allow a per-repository security threshold (e.g. allow all, allow only signed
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
signing roles, with different keys:

- Delegation to unauthentified maintainers
- Snapshot signing
- Timestamp signing

Each depends on the results from the previous one.



[tuf]: http://theupdateframework.com/
[python-tuf]: http://www.python.org/dev/peps/pep-0458/
[ruby-tuf]: https://corner.squareup.com/2013/12/securing-rubygems-with-tuf-part-1.html
[haskell-tuf]: http://www.well-typed.com/blog/2015/04/improving-hackage-security/
[thandy]: http://google-opensource.blogspot.jp/2009/03/thandy-secure-update-for-tor.html
[nocrypto]: http://opam.ocaml.org/packages/nocrypto/nocrypto.0.3.1/
[tuf-tests]: https://github.com/theupdateframework/tuf/tree/develop/tests
[tuf-spec]: https://raw.githubusercontent.com/theupdateframework/tuf/develop/docs/tuf-spec.txt
[tuf-spec-priorities]: https://github.com/theupdateframework/tuf/blob/e034be2687fa4eacc6c05ffff8a0d8a387eb3d20/docs/tuf-spec.txt#L632
