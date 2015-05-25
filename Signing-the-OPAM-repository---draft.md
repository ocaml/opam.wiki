# Signing the OPAM repository (draft)

The purpose of this proposal is to enable a secure distribution of
OCaml packages. The package repository does not have to be trusted if
package developers sign their releases.

Like [Python's pip][python-tuf], [Ruby's gems][ruby-tuf] or more recently
[Haskell's hackage][haskell-tuf], we are going to implement a flavour of The
Upgrade Framework ([TUF][tuf]). This is good because:

- it has been designed by people who [know the stuff][thandy] much better than
  us
- it is built upon a threat model including many kinds of attacks, and there are
  some non-obvious ones (see the [specification][tuf-spec])
- it has been thoroughly reviewed
- following it may help us avoid a lot of mistakes

Importantly, it doesn't enforce any specific cryptography, allowing us to go
with what we have [at the moment][nocrypto] in native OCaml, and evolve later,
_e.g._ by allowing ed25519.

There are several differences between the goal of TUF and opam, namely
TUF distributes a directory structure containing the code archive,
whereas opam distributes metadata about OCaml packages. Opam uses git
(and GitHub at the moment) as a first class citizen: new packages are
submitted as pull requests by maintainers who already have a GitHub
account.

Note that TUF specifies the signing hierarchy and the format to deliver and
check signatures, but allows a lot of flexibility in how the original files are
signed: we can have packages automatically signed on the official repository, or
individually signed by developers. Or indeed allow both, depending on the
package.

Below, we tried to explain the specifics of our implementation, and mostly the
user and maintainer-visible changes. It should be understandable without prior
knowledge of TUF.

We are inspired by [Haskell's adjustments][haskell-tuf-git] (and
[e2e][haskell-tuf-e2e]) to TUF using a git repository for packages. A
signed repository and signed packages are orthogonal. In this
proposal, we aim for both, but will describe them independently.

## Threat model

- An attacker can compromise at least one of the package distribution
  system's online trusted keys.

- An attacker compromising multiple keys may do so at once or over a
  period of time.

- An attacker can respond to client requests (MITM or server
  compromise) during downloading of the repository, a package, and
  also while uploading a new package release.

- An attacker knows of vulnerabilities in historical versions of one or
  more packages, but not in any current version (protecting against
  zero-day exploits is emphatically out-of-scope).

- Offline keys are safe and securely stored.

An attacker is considered successful if they can cause a client to
build and install (or leave installed) something other than the most
up-to-date version of the software the client is updating. If the
attacker is preventing the installation of updates, they want clients
to not realize there is anything wrong.

## Attacks

- Arbitrary package: an attacker should not be able to provide a package
  they created in place of a package a user wants to install (via MITM
  during package upload, package download, or server compromise).

- Rollback attacks: an attacker should not be able to trick clients into
  installing software that is older than that which the client
  previously knew to be available.

- Indefinite freeze attacks: an attacker should not be able to respond
  to client requests with the same, outdated metadata without the
  client being aware of the problem.

- Endless data attacks: an attacker should not be able to respond to
  client requests with huge amounts of data (extremely large files)
  that interfere with the client's system.

- Slow retrieval attacks: an attacker should not be able to prevent
  clients from being aware of interference with receiving updates by
  responding to client requests so slowly that automated updates never
  complete.

- Extraneous dependencies attacks: an attacker should not be able to
  cause clients to download or install software dependencies that are
  not the intended dependencies.

- Mix-and-match attacks: an attacker should not be able to trick clients
  into using a combination of metadata that never existed together on
  the repository at the same time.

- Malicious repository mirrors: should not be able to prevent updates
  from good mirrors.

- Wrong author attack: an attacker should not be able to upload a new
  version of a package for which he is not the real maintainer.

## Trust

A difficult problem in a cryptosystem is key distribution. In TUF and
this proposal, a set of root keys are distributed with OPAM. A
threshold of these root keys need to sign (transitively) all keys
which are used to verify opam repository and its packages.

### Root keys

The root of trust is stored in a set of root keys. In the case of the official
OPAM OCaml repository, the public keys are to be stored
in the OPAM source, allowing it to validate the whole trust chain. The private
keys will be held by the OPAM and repository maintainers, and stored securely
offline, preferably on unplugged storage: these keys are only used to sign the
top-level keys.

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
- Someone in the OCaml team ?

For other repositories, there will be three options:
- no signatures (backwards compatible ?), _e.g._ for local network repositories.
  This should be allowed, but with proper warnings.
- trust on first use: get the root keys on first access, let the user confirm
  their fingerprints, then fully trust them.
- let the user manually supply the root keys.

### Targets (repository maintainer) keys

These keys are held by the repository maintainers, and directly signed by the
root keys. They can be used to directly sign packages (`signature` files),
because repository maintainers may often have to fix dependencies or metadata
issues without needing to wait for the package maintainer ; but most importantly
they can sign developer keys and _delegations_ of specific packages to those,
after their holders have verified the developer's identities.

These keys have a high security potential, and will be needed to:
- sign developer keys
- sign delegations -- that may be done in batch every now and then, so not too
  frequently
- sign hotfixes -- that may be needed more often (such as adjusting version
  constraints)
- sign removals -- to allow removal of packages (normally, once a package has
  been added, it can't be changed or removed by another author, even if it had
  not been manually validated)

They will probably need to be on the repository maintainers work computers, but
should be passphrase-protected.

> Louis: would a quorum be suitable for the actions that allow repository
> maintainers to break the linearity condition ? We probably should get the
> opinion of the repository maintainers on that.

> hannes: I think having a quorum would be very beneficial here, esp for
> hotfixes (for code review anyways) and removals (or reassigning delegations).
> the snapshot bot and opam client will have to deal with "things not having
> quorum yet" (and discard those changes). RM can just sign the annotated tag. 

### Delegated developer keys

These are keys held by individual package maintainers. To make the overhead as
low as possible when submitting or updating OPAM packages, we propose to make it
almost transparent through the use of the `opam-publish` tool, that already
gathers the metadata and fills pull-requests to the main repository's git.

The developer key is automatically generated, stored optionally encrypted on the
developer's computer, and the public part included when needed in the pull
request, together with a file claiming ownership of the new package, and the
signature of the package. This claim will be valid as long as no former
conflicting claim exists on the repository, and until overriden or revoked by a
repository maintainer, with due credentials. This condition will be validated by
checking the git history of the repository.

This leaves the package signed end-to-end, but with unverified authorship. After
a quarantine period and/or verifications, the repository maintainers may sign
the developer key and ownership themselves, securing authorship of this package
and giving it a higher level of trust; further changes in the delegation of
trust for this package will require their manual intervention.

> Louis: should the claim (a.k.a. delegation) be signed by the author ? It would
> be nice if the author could further sign a different delegation, adding
> co-authors, changing key or transferring ownership. Acting deletion of the
> package could then be done by changing for a delegation to nobody. This would
> be similar to the way the root keys are updated.

> This would reduce the need for intervention of the repo maintainers when the
> authors are cooperative, and avoid the need to promote the package to
> "verified authorship" to act a delegation change.

> hannes: yes, and this is another incentive to have the delegation within
> `packages/foo/delegation` instead of `auth/delegates/packages`

### Snapshot/Timestamp key

To automatically guarantee consistency of snapshots, we use a snapshot key, held
by a specific bot running on the repository servers.

It is indeed important to guarantee the consistency of metadata, to avoid _e.g._
mix-and-match and freeze attacks, or keeping a key revocation from the knowledge
of a client. While TUF achieves this using automatically signed snapshots and
timestamp files, we use a git repository, so signing a full snapshot is as easy
as signing a git commit: this will be done by adding an annotated tag, in OPAM
format, containing a timestamp and signature.

The tag should be re-signed frequently (every hour) with a new timestamp, so
that clients know not to expect tags older than a threshold (one day) --
this allows detection of freeze attacks.

The bot will also be responsible for verifying the validity of commits between
two updates, so that no unverified delegations have been removed or replaced
(without proper signature), for example.

> hannes: in the (now) current setting, the snapshot bot only timestamps (and
> thus helps to prevent freeze attacks)?

### Initial bootstrap

We'll need to start somewhere, and the current repository isn't signed. This
shouldn't be too problematic: we can delegate current packages explicitely to a
`default-unverified` key and batch sign them as a start.
It is only needed once, so we don't even need to keep the private key.

## Signing packages

Currently, an "OPAM package" consists of:
- an `opam` file
- a `descr` file
- a `url` file, containing the upstream archive URL and MD5 checksum
- optionally, some files to be copied over the source in a `files` subdirectory

We will be adding a `signature` file, containing the size and checksums of
`opam`, `descr`, `url` and any file in `files/`, as well as of the upstream
archive. This file will follow the OPAM syntax standard, and supersedes the
checksums in `url`, which could be removed. Several checksum algorithms should
be supported, and the checksums tagged, so that it can be easily extended,
_e.g._:

```
checksums: [
  ["opam" 901 [ sha1 "7f9bc3cc8a43bd8047656975bec20b578eb7eed9" md5 "1234567890" ] ]
  ["descr" 448 [ sha1 "8541f98524d22eeb6dd669f1e9cddef302182333" ] ]
  ["url" 112 [ sha1 "0a07dd3208baf4726015d656bc916e00cd33732c" ] ]
  ["files/ocaml.4.02.patch" 17243 [ sha1 "b3995688b9fd6f5ebd0dc4669fc113c631340fde" ] ]
  [archive 908460 [ sha1 "ec5642fd2faf3ebd9a28f9de85acce0743e53cc2" ] ]
]
signatures: [
  ["f5ebd0dc46" "RSASSA-PSS" "..."]
]
```

The file list, with their size and any number of hashes are provided, and the
special "archive" entry corresponds to the upstream tarball. Downloads of an
archive is done with prior knowledge of the file size and hash: this avoids
infinite-data-stream attacks. Before any file is processed -- even before
parsing -- it is verified.

The compiler definitions don't escape signing, and should have similar
`signature` files including their `.comp`, their `.descr`, the upstream compiler
sources and any upstream patches. All the above on package signing applies in
the same way to compiler signing. Note that this forbids "latest upstream"
descriptions like `4.03.0+trunk` that targets
`https://github.com/ocaml/ocaml/tarball/trunk` (that would be solved by making
compilers-as-packages mainstream and using package pinning).

Similarly to what happens currently, a bot downloads the compiler pull requests
and transforms them into signed PR updates; thus trunk could be signed in a
similar way, after each update.

## Linearity conditions

These are checked by the signing bot, as well as the client software itself. Each
commit can be checked individually (together with its annotated tags, which
might contain required signatures). The global invariants are:
 - the number of packages increased
 - the number of maintainer keys increased
 - delegations did not get deleted
 - if something got deleted, this commit has been (annotated) tagged and signed by a repository maintainer

Each commit is either an addition of a package (including a new release):
- if a delegation for this package exists, the new release must be signed with
  the delegated key
- no delegation: all good

or a modification of an existing one
- if delegated, check signature

or a removal of a package
- check annotated tag for RM signatures

or an addition of a delegation
- must be signed

or a deletion/modification of a delegation
- commit must be annotated and signed

or an addition of a developer key
- check signature done by RM (if there is a signature)

or a deletion/modification of a developer key
- must be signed by RM

or modification of root keys
- counter increased, at least one valid signature

## Developer keys

What are the interesting properties of such a key?
- access to the given GitHub account
- reads mail at the given address

Those properties can be checked automatically (see keybase.io).
In additioan, a web of trust of keys is established by key signing parties,
mainly done by RM.


## Signing repository

The repository is periodically signed with a snapshot key. In order to achieve
this, a current snapshot is fetched.
If it is consistent, the commits are pulled in, the tag
`signed` is deleted, and a new annotated tag `signed` is created. The annotation
contains:
```
timestamp: "201505012342"
commit: "ffddffddffdd"
author: "signing bot"
```
and is signed with the snapshot key.

This annotation uses, as everything else in this document, the OPAM syntax.

> Louis: would there be a point in keeping the older signatures ?
> hannes: I don't see any point.. if snapshot key is stolen, they can be forged anyways

## Work and changes involved

### OPAM

Rewrite the default HTTP repository synchronisation module to use git fetch,
verify, and git pull. This should be fully transparent, except:
- in the cases of errors, of course
- when registering a non-official repository
- for some warnings with features that disable signatures, like source pinning
  (probably only the first time would be good)

Include the public root keys for the default repository, and implement
management of updated keys in `~/.opam/repo/name`.

Handle the new formats for checksums and non-repackaged archives.

Allow a per-repository security threshold (_e.g._ allow all, allow only signed
packages, allow only packages signed by any verified key, allow only packages
signed by their verified maintainer). It should be easy but explicit to add a
local network, unsigned repository. Backends other than HTTP won't be signed
anyway (git, local, rsync...).

### opam-publish

Generate keys, handle locally stored keys, generate `signature` files, handle
signing, submit signatures, check ownership, request new ownership, request
ownership change (which requires repository maintainer intervention), delete
maintainer, delete package.

Manage local keys.

### opam-admin

Most operations on signatures and keys will be implemented as independent
modules (as to be usable from _e.g._ unikernels working on the repository). We
should also make them available from `opam-admin`, for testing and manual
management.

- fetch the archives (but don't repackage as `pkg+opam.tar.gz` anymore)
- allow all useful operations for repository maintainers:
  * manage their keys
  * sign changed packages directly
  * sign delegations to validated author keys (and their digest)
  * validate signatures, print reports
- generate archives for faster downloading of the full repo (like the old
  `index.tar.gz`) ?
- generate signed snapshots (same as the snapshot bot, for testing)

### Signing bots

If we don't want to have this processed on the publicly visible host
serving the repository, we'll need a mechanism to fetch the repository, add
stuff to it, and submit it back to the main repository server. There are two
roles:

- Signing of git commits

Each depending on the results from the previous one. We'd probably be good with
a single mechanism doing the three for now (and using the same key for the three
roles) ; but should make it so that it can easily be made separate if needed.

Doing this through mirage unikernels would be cool, and provide good isolation.
We could imagine running this process regularly:

- [unikernel] fetch changes from the repository's git (GitHub)
- [unikernel] check for consistency
- [unikernel] rebase the previous automatic delegations on top
- [unikernel] generate and sign the `signed` tag
- [unikernel] push back to a release branch

### Travis

The testing process run on Travis should double-check the consistency of
signatures to help repository maintainers out. It would be nice to have it
report back on the pull-request tracker (there is plenty of information we would
like to have there already).

Also, it will need a way to assume correct delegation of the tested package,
while using the signed repository otherwise. It should do the same linearity checks as the signing bots.

## Some more detailed scenarios

### File layout

* `signature` files are added within individual package version directories
* a new `/auth` root directory is added, containing all other tuf information

```
repository root /
|--packages/
|  |--pkgname/
|  |  |--pkgname.version1
|  |  |  |--opam
|  |  |  |--descr
|  |  |  |--url
|  |  |  `--signature                  - signed by author1
|  |  `--pkgname.version2 ...
|  `--pkgname2/ ...
|--compilers/
|  |--version/
|  |  |--version+patch/
|  |  |  |--version+patch.comp
|  |  |  |--version+patch.descr
|  |  |  `--version+patch.signature
|  |  `--version+patch2/ ...
|  `--version2/ ...
`--auth/
   |--root
   |--keys/
   |  |--author1-email                 - signed by repo maint. once verified
   |  `--author2-email ...
   `--delegates/
      |--packages/
      |  |--pkgname                    - signed by repo maint. once verified
      |  `--pkgname2 ...
      `--compilers/ ...
```

The signature of the snapshot is contained in the annotated `signed` tag.

`/auth/root` contains the (new set of) root keys, the repository maintainers
("targets") keys, and the snapshot keys (the
last two being possibly the same). It's signed by the root
keys. Keys (including root keys) are revoked simply by removing them from the
set. The file should _still_ be signed by revoked keys, though, to allow update
of clients lagging behind. In `auth/root`, a monotonic increasing counter is present
which is incremented on each change of the key data.

`/auth/keys/author1-email` contains the public key for author1; the email is
used as keyid for this package maintainer's key. When delegating, there should
be a warning if it doesn't match the `maintainer` field of the package. Once the
author is verified, this is signed by repository maintainers.

> hannes: delegations can also very nicely life in `packages/pkgname/delegate` (which I prefer... have files where they belong, not scattered around). `auth` only needs to contain `root` and the maintainer keys (we can also have for single-package maintainers keys in `packages/pkgname/author`)

`/auth/delegates/packages/pkgname` delegates ownership on versions of package
`pkgname`. The file contains version constraints associated with keyids. It may
be signed directly by repository maintainers (which is only valid if the key
itself is also signed), or, by default, will be unsigned on the public git, and
automatically signed on the http server by the `unverified` key.

### `opam init` and `update` scenario

On `init`, the client would first fetch the `signed` tag of the repository, check
its signature against its built-in root public keys
(or user-supplied, if any, for non-official repositories), then forwards the local
master branch to the `signed` tag, and verifies and registers the keys in
`auth/root` -- including new root keys, and revoking keys that wouldn't appear
anymore.

> Louis: on first run, the signed tag can't be checked before we get to
> `auth/root`, because we don't know the snapshot key yet. I think we should
> actually read `auth/root` before checking the signature of the tag ? (And
> only register the new keys if the tag is consistent too, i.e. suppose the new
> keys, check the tag, and rollback and abort if anything is wrong).

Then we have a fully trusted image of the repository on disk. When later a
package archive is needed, we download with the known size as upper limit --
whether we download it from the OPAM mirror or from its upstream.

On subsequent runs of opam, the same linearity checks are done as by the
signing bot.

### `opam-publish` scenario

* The first time a developer runs `opam-publish submit`, a developer key is
  generated, and stored locally, unencrypted. This avoids most overhead for
  package maintainers, and the repository maintainers can easily revoke the key
  if compromised.
* Upon `opam-publish submit`, the package is signed using the key, and the
  signature is included in the submission.
* If the key is not already registered, it is added to
  `/auth/delegates/keys` within the pull-request, unsigned.
* If the key is known, and delegation for this package matches, all is good
* Otherwise, if there is no existing delegation, add an unsigned
  `/auth/delegates/package-name` with the developer's keyid as maintainer.
* If there is an existing delegation, this will require manual
  intervention from the repository managers, and the pull-request message should
  be explicit about it (also the user needs to specify if the PR should contain
  an addition or a replacement for the delegation). In case of a
  delegation, this needs re-signing by repository maintainers.

> Louis: here, a signature of the commit by repository maintainers could help
> too, for just replacing an unsigned maintainer with another one, without
> promoting him to verified. That sounds like a useful mechanism for bypassing
> the bot's linearity checks, which we'll probably need here and there.

> hannes: `replacing an unsigned maintainer with another one without promoting him to verified` <- I disagree with this scenario and would not enable it.

> hannes says: what is crucial to know about a maintainer? maybe that their
> email address is valid? if so, we could have a email verification system
> bot that sends an email to the given address, and expects the maintainer
> to interact with a website... thus the correlation between maintainer email
> and public key can be proven ([pypi does sth like that](https://pypi.python.org/pypi?:action=register_form))

> > Louis: hm, that could be a nice idea: the signing bot should provide a
> listing of new automatic delegations, that could be then processed this way,
> and made available to repository maintainers when they're ready to check and
> sign for package maintainers.

> Since we already have GitHub accounts, maybe we could also automate some
> checks on that.

## Security analysis

We claim the security above:

- Arbitrary package: if an existing package is not signed, it is not
  installed. Anybody can submit new unclaimed packages.

- Rollback attacks: if the signing bot detects deletions of packages, it
  refuses to sign.

- Indefinite freeze attacks: the signing bot periodically signs tags, if
  a client does not receive updates for a longer period, it will notice.

- Endless data attacks: we rely on the git protocol and this does not defend
  against endless data. Downloading of package archive (of which the origin may
  be any mirror), though, can be protected.

- Slow retrieval attacks: same as above.

- Extraneous dependencies attacks: if the signature does not match, it
  is not accepted.

- Mix-and-match attacks: the repository has a linearity condition, and
  partial repositories are not possible.

- Malicious repository mirrors: if the signature does not match, reject.

- Wrong author attack: if the maintainer is not in the delegation, reject.

### GitHub repository

Is the link between GitHub (opam-repository) and the signing bot special?
If there is a MITM on this link, they can add arbitrary new packages, but
due to missing signatures only custom universes. No existing package can
be altered or deleted, otherwise consistency condition above does not hold
anymore and the signing bot will not sign.

> NOTE: the `provides` field -- yet unimplemented, see the document in
> `opam/doc/design` -- could provide a vector in this case, by advertising a
> replacement for a popular package.
> hannes says: either packages with `provides` needs repo maintainer signatures,
> or this feature should be avoided in opam at all.

### Snapshot key

If the snapshot key is compromised, an attacker would be able to:

- Add arbitrary (non already existing) packages, as above.

- Replace or remove unverified authors, and consequently, packages without
  verified authors.

- Remove any packages (this could be prevented for verified packages by having
  authors sign a bundle of their packages, and failing if any one is missing.
  This would be much more heavy-weight to maintain, though, and doesn't seem
  worth it).

- Rollback or mix-and-match; mitigated by adding iteration indexes to every
  signed files, so that we can refuse any rollback to a file older than what has
  been seen already on the client-side.

- Freeze, by forever re-signing the `signed` tag with an updated timestamp.

Most importantly, he won't be able to tamper with existing packages with
verified authors: repository maintainers are known from the root file, which is
required, their `auth/delegates/maintainer-id` files are required and must be
signed by their keys, and they list all verified delegations: if any is missing
or invalid, the update is blocked. As seen above, this doesn't prevent deletion
though.

> hannes: i do not understand the last paragraph in the new setting..

Since all widely used packages are expected to have verified authors quickly,
this hudgely reduces the potential of an attack, even with a compromised
snapshot key.

The attacks above would also require either a MITM between the repository and
the client, or a compromise of the opam repository: in the latter case, since
the linearity check can be reproduced from anywhere (and possibly even from the
opam clients):

- any tamper could be detected very quickly, and measures taken.
- a freeze would be detected as soon as a package maintainer checks that his
  package is really online. That currently happens
  [several times a day][opam-repo-pulse].

The repository would then just have to be reset to before the attack, which git
makes as easy as it can get, and the holders of the root keys would sign a new
`/auth/root`, revoking the compromised snapshot key and introducing a new one.

In the time before the signing bot can be put back online with the new snapshot
key -- _i.e._ the breach has been found and fixed -- a maintainer could manually
sign time-stamped tags before they expire (_e.g._ once a day) so as not to hold
updates.

### RM keys

Repository maintainers are powerful, they can modify existing opam files and
sign them (as hotfix), introduce new delegations for packages, etc.).

If a RM key is compromised, the attacker could introduce new packages (or
releases thereof, or delegate existing packages to someone else (the attacker
herself)), and introduce new constraints to those new packages (which could
be compromised).

Since a RM is so powerful (as in the current setup), each such change should
require a quorum of at least 2. This also means that a second RM must review
changes introduced by a RM.

### TODO: setup your own trust
### TODO: setup your own repository

## Difference to TUF

- we use git
- thus get linearity "for free"
- and already have a hash over the entire repository
- TUF provides a mechanism for delegation, but it's both heavier and not
  expressive enough for what we wanted -- delegate to packages directly.
- We split in lots more files, and per-package ones, to fit with and nicely
  extend the git-based workflow that made the success of OPAM. The original TUF
  would have big json files signing for a lot of files, and likely to conflict.
  Both packagers and repository maintainers should be able to safely work
  concurrently without issue.
- instead of a single file with all signed packages by a specific maintainer, one file per package

The latter two were problematic in an intermediate design, but since we now use
git, partial repositories cannot exist anymore (otherwise the commit hash won't
verify).

### Differences to Haskell:

- use TUF keys, not gpg
- e2e signing

### There are too many keys around, why?

GitHub already requires some ssh keys to secure the connection. Git enables
signing of commits and tags using GPG. But we use the TUF proposal, primarily
because it is a lightweight trust management which has been reviewed within the
TUF setting, and we can easily build it with libraries available in OCaml. In this
way we can easily deploy unikernels as signing bots.

[tuf]: http://theupdateframework.com/
[python-tuf]: http://www.python.org/dev/peps/pep-0458/
[ruby-tuf]: https://corner.squareup.com/2013/12/securing-rubygems-with-tuf-part-1.html
[haskell-tuf]: http://www.well-typed.com/blog/2015/04/improving-hackage-security/
[haskell-tuf-git]: https://github.com/commercialhaskell/commercialhaskell/wiki/Git-backed-Hackage-index-signing-and-distribution
[haskell-tuf-e2e]: https://github.com/commercialhaskell/commercialhaskell/wiki/Package-signing-detailed-propsal
[thandy]: http://google-opensource.blogspot.jp/2009/03/thandy-secure-update-for-tor.html
[nocrypto]: http://opam.ocaml.org/packages/nocrypto/nocrypto.0.3.1/
[tuf-tests]: https://github.com/theupdateframework/tuf/tree/develop/tests
[tuf-spec]: https://raw.githubusercontent.com/theupdateframework/tuf/develop/docs/tuf-spec.txt
[tuf-spec-priorities]: https://github.com/theupdateframework/tuf/blob/e034be2687fa4eacc6c05ffff8a0d8a387eb3d20/docs/tuf-spec.txt#L632
[opam-format]: https://opam.ocaml.org/doc/Manual.html#Generalfileformat
[opam-repo-pulse]: https://github.com/ocaml/opam-repository/pulse
