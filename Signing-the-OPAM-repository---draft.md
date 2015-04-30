# Signing the OPAM repository (draft)

Like [Python's pip][python-tuf], [Ruby's gems][ruby-tuf] or more recently
[Haskell's hackage][haskell-tuf], we are going to implement a flavour of The
Upgrade Framework ([TUF][tuf]). This is good because:

- it has been designed by people who [know the stuff][thandy] much better than
  us
- it is built upon a threat model including many kinds of attacks, and there are
  some non-obvious ones (see the [specification][tuf-spec])
- it has been thoroughly reviewed
- following it may help us avoid a lot of mistakes
- having a compatible implementation will provide us with
  [existing tests][tuf-tests] (although striving for compatibility may not be
  worth it, as it doesn't fill our needs in some areas)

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
knowledge of TUF.

## Trust chain

### Root keys

The root of trust is stored in a set of root keys. In the case of the official
OPAM OCaml repository (http://opam.ocaml.org), the public keys are to be stored
in the OPAM source, allowing it to validate the whole trust chain. The private
keys will be held by the OPAM and repository maintainers, and stored securely
offline, preferably on unplugged storage: they are only needed originally to
sign the other keys. These keys are only used to sign the top-level keys.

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
  This will probably be the case for any non-http repository (git, rsync...).
  This should be allowed, but with proper warnings.
- trust on first use: get the root keys on first access, show their fingerprint,
  then fully trust them.
- let the user manually supply the root keys

### Targets (repository maintainer) keys

These keys are held by the repository maintainers, and directly signed by the
root keys. They can be used to directly sign packages (`signature` files),
because repository maintainers may often have to fix dependencies or metadata
issues without needing to wait for the package maintainer ; but most importantly
they can sign developer keys and _delegations_ of specific packages to those,
after their holders have verified the developer's identities.

These keys have a high security potential, and will be needed to:
- sign delegations -- that may be done in batch every now and then, so not too
  frequently
- sign hotfixes -- that may be needed more often (such as adjusting version
  constraints)

They will probably need to be on the repository maintainers work computers, but
should be passphrase-protected. Requiring a quorum seems a bit heavy on the
maintainers: we could require it for delegations, but there is no point if it's
not required for hotfixes.

### Delegated developer keys

These are keys held by individual package maintainers. To make the overhead as
low as possible when submitting or updating OPAM packages, we propose to make it
almost transparent through the use of the `opam-publish` tool, that already
gathers the metadata and fills pull-requests to the main repository's git.

The developer key is automatically generated, stored unencrypted, and the public
part included when needed in the pull request, together with the new package
signature, and an authorship request. Authorship requests are automatically
accepted on the repository in the absence of conflicts, leaving the package
signed but with unverified authorship ; after a quarantine period or
verifications, repository maintainers may sign the developer key and delegation
themselves, securing authorship of this package and giving it a higher level of
trust; further changes in the delegation of trust for this package will require
their manual intervention.

### "Unverified" key

This is held by a bot that is responsible for automatically accepting
delegations for new (or not yet delegated) packages. This provides a lower, yet
reasonably high security level for newer or less mainstream packages, but makes
it much quicker and easier to accept the new stuff (the repository maintainers
will just have to merge the pull-request, and can later, after verification, do
a batch of delegation signing).

The `unverified` key is online, and has lower security than the maintainer keys:
an attacker could also otherwise get access to the signing bot on the repository
by passing a malicious PR, or performing a MITM between the repository server
and GitHub. We'll need to secure the way we fetch from GitHub as much as
possible: either use ssh (with pre-filled host key), or https with GitHub's
certificate being hard-coded. As already common practice in opam-repository, we
forbid forced git updates, and additionally check that the submitted patches
don't remove or replace delegations. Therefore, once a delegation is in the
repository, and has been signed by the `unverified` key, it cannot be removed
without a signature of a repository manager.

> hannes: what do you mean with this? "only allow a certain form of patches on
> the authorship delegation metadata?"

> > Louis: forbid patches that remove alredy signed delegations, for example:
> it's a bit stronger than just refusing forced pushes.

> hannes says: how to deal with deletions in general:
> - do we expect packages to be removed from opam-repository?
> - do we expect package/repo maintainers to be removed from opam-repository?


> > Louis: package removal: may happen now and then; should we hold the update
> if a signed package with a signed maintainer and delegation can't be found ?
> This would require developers to sign once for all their signatures... I think
> relying on `snapshot` for that is enough, snapshot itself accepting removes ?
> That means indeed that an attacker tricking the bot could remove any
> packages... but otherwise all signing entities need a signed digest of all
> they signed for (well, like in the original TUF spec I think)

> maintainer removal: I guess that may happen. We would need repository
> maintainers to have a way of securely allowing the signing bot to accept
> removals, e.g. for removing a package and its maintainer at once. Just keep an
> empty, signed delegation file (hey, that should contain the package name,
> thinking of it, oterhwise -- without an signed digest -- one could just
> rename a delegation file!) ?

A successful attacker would then be able to create new packages and modify
unauthentified ones, but wouldn't be able to modify any existing package that
has a verified author. This makes sense because we expect most popular and
widely used packages to have verified authors quickly, and new or otherwise
little used packages from unknown authors don't provide the same benefit to an
attacker. Since all metadata is signed, it's also not possible to add
dependencies to existing packages and have a malicious one be pulled this way.

> hannes says: imagine the unauthentified bot has a linearity condition, and
> does not accept delegations/public keys to be removed once established. then
> an attacker might only introduce new packages.

> > Louis: Yes ! That's what I had in mind above with "a certain form of
> patches". This is true for a signing-bot MITM, but not for a key compromise,
> of course.

> NOTE: the `provides` field -- yet unimplemented, see the document in
> `opam/doc/design` -- could provide a vector in this case, by advertising a
> replacement for a popular package.

A bot directly signing for unverified packages would actually provide exactly
the same level of security. The point of going through a developer signature is
to allow the repository maintainers to easily promote authors to the verified
set after a quarantine period, and that (supposing the unverified key stays
safe) you can't tamper with a package someone has already claimed ownership of
without a manual operation from the repository maintainers.

> TODO: with the latter, how can we do that when legit ? Requiring a switch to a
> verified package seems a bit weird.

### Initial unverified maintainer key

We'll need to start somewhere, and the current repository isn't signed. This
shouldn't be too problematic: we can delegate current packages to a
`default-unverified` key and batch sign them as a start. It could be used to
sign all packages without delegation (or, if we want to enforce delegation,
delegate everything to it explicitly as a start). It should only be needed
once, so we don't even need to keep the private key once done.

### Snapshot/Timestamp key

It is also important to guarantee the consistency of metadata, to avoid _e.g._
mix-and-match attacks, or keeping a key revocation from the knowledge of a
client. After each update, before being published on the HTTP server, the sizes
and hashes of all TUF metadata files are gathered in a `snapshot` file, that is
then signed by the `snapshot` key. This also allows the client to download only
new or changed TUF files.

This doesn't include hashes of final, package files: those are in the target
files which sign for them.

TUF also includes a Timestamp key that may be used directly on the hosting
server to re-sign frequently with a timestamp: this prevents (or at least
detects) freeze attacks, where a MITM keeps providing an old mirror of the
repository. This isn't as critical in our case, so signing a timestamp in the
same process and setting a maximum delay between two runs should be enough.

This could be integrated into opam-admin, or possibly also into a separate
unikernel holding the `snapshot` key. To keep things simple, we could have a
single unikernel with a single key for the `unverified` delegations and
`snapshots`. We'll keep the roles separate for flexibility, but may give them
the same keyid if they have equivalent levels of security.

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
file-version: 1
checksums: [
  ["opam" 901 "sha1:7f9bc3cc8a43bd8047656975bec20b578eb7eed9"]
  ["descr" 448 "sha1:8541f98524d22eeb6dd669f1e9cddef302182333"]
  ["url" 112 "sha1:0a07dd3208baf4726015d656bc916e00cd33732c"]
  ["files/ocaml.4.02.patch" 17243 "sha1:b3995688b9fd6f5ebd0dc4669fc113c631340fde"]
  [archive 908460 "sha1:ec5642fd2faf3ebd9a28f9de85acce0743e53cc2"]
]
signatures: [
  ["f5ebd0dc46" "RSASSA-PSS" "..."]
]
```

> hannes says: I'd like to be explicit here:
> `[ name: "opam" ; size: 901 ; [ hash: "sha1" ; value: "7f9bc3cc8a43bd8047656975bec20b578eb7eed9" ] ]`

> > Louis: hm, but that doesn't fit in opam syntax: we'd be better of with json
> if we want field names. Or we could use fields and the (completely unused, as
> of now) top-level sections:
>
>     file "opam" {
>       size: 901
>       checksums: [ sha1 "7f9bc3cc8a43bd8047656975bec20b578eb7eed9"
>                    md5 "..." ]
>     }
>
> The alternative being just anonymous lists
> `["opam" 901 [sha1 "..." md5 "..."]]`.

> and `archive` should be `my-package-0.1.tar.gz`, not something magic!
> `[ keyid: "f5ebd0dc46" ; sig: "RSASSA-PSS" ; value: "..." ]`

> > Louis: Why ? the file may be mirrored with a different name, we don't really
> care, and the full URL is already signed... It seems fairly consistent to me
> since it lives in a different scope as the others: how do we know we shouldn't
> try to download it from `/packages/foo/foo.1/` if we just put a filename ?

The file list, with their size and any number of hashes are provided, and the
special "archive" entry corresponds to the upstream tarball. Any download
(except the first, but it may have an upper bound) should be done with prior
knowledge of the file size and hash: this avoids infinite-data-stream attacks,
and verification before any use of the file -- even parsing -- is made.

The `file-version` field is a strictly increasing integer that provides
protection against roll-back attacks.

The compiler definitions don't escape signing, and should have similar
`signature` files including their `.comp`, their `.descr`, the upstream compiler
sources and any upstream patches. All the above on package signing applies in
the same way to compiler signing. Note that this forbids "latest upstream"
descriptions like `4.03.0+trunk` that targets
`https://github.com/ocaml/ocaml/tarball/trunk` (that would be solved by making
compilers-as-packages mainstream and using package pinning).

> hannes says: compiler PR updates can also be automatically by another bot/unikernel

## Work and changes involved

### OPAM

Rewrite the default HTTP repository synchronisation module, implementing a TUF
client with key management and secure downloads / synchronisation. This should
be fully transparent, except:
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
ownership change (which requires repository maintainer intervention).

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
- sign unverified delegations (same as the delegation bot, for testing)

### Signing bots

If we don't want to have this processed on the publicly visible http host
serving the repository, we'll need a mechanism to fetch the repository, add
stuff to it, and submit it back to the main repository server. There are three
roles:

- Delegation to unverified maintainers (OPAM specific)
- Snapshot signing (specified in TUF)
- Timestamp signing (specified in TUF)

Each depending on the results from the previous one. We'd probably be good with
a single mechanism doing the three for now (and using the same key for the three
roles) ; but should make it so that it can easily be made separate if needed.

Doing this through mirage unikernels would be cool, and provide good isolation.
We could imagine running this process regularly:

- [unikernel] fetch changes from the repository's git (GitHub)
- [unikernel] rebase the previous automatic delegations on top
- [unikernel] check delegations; sign the ones that are not yet signed and don't
  conflict with the `unverified` key; commit (amend) (**TODO**: if we do it this
  way, how can we revoke or change unverified delegations ?)
- [unikernel] (optional) generate a tarball index for faster download
- [unikernel] generate and sign the global snapshot file
- [unikernel] generate and sign the timestamp file
- [unikernel] commit and push back to a branch on the public-facing http host
- [http host] double-check signatures (?)
- [http host] update the package archive mirror by checking the checksums (what
  to do on bad archives ?)
- [http host] update web pages, etc.
- [http host] swap the old and new versions of the repository

Alternatively, the timestamps could be done directly on the http host and
re-generated frequently, the unikernel keeping silent when there are no changes.

> TODO: swapping the repository directory doesn't ensure clients aren't in the
> middle of updating at that point. They can start over in case of
> inconsistencies, but if updates are too frequent this may become a problem.
> Serving a global, tarred index (see below) provides a partial solution ; TUF
> otherwise proposes to serve files prefixed with their hashes, and add the new
> files while keeping the old ones, garbage collecting now and then: clients
> always know the hash they are looking for, except for the initial
> `timestamp` download, so that is fine. Such a mechanism could be added
> afterwards, if we keep a non-prefixed file (or symlink) for the latest
> version. My feeling is that this should be handled at the server level though
> -- transaction like http sessions using irmin ?

### Travis

The testing process run on Travis should double-check the consistency of
signatures to help repository maintainers out. It would be nice to have it
report back on the pull-request tracker (there is plenty of information we would
like to have there already).

Also, it will need a way to assume correct delegation of the tested package,
while using the signed repository otherwise. We might want to implement the same
behaviour in here and for git-hosted repositories (which would have no
unverified delegations, no snapshot, no timestamp, so we would have to assume
those.)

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
   |--delegates/
   |  |--packages/
   |  |  |--pkgname                    - signed by repo maint. once verified
   |  |  `--pkgname2 ...
   |  |--compilers/ ...
   |  `--maintainer-id ...             - hashes of maint's verified delegations
   |--snapshot
   `--timestamp
```

We may additionally have `/archives/` on the http-served repository, but it's
a simple mirror and we already have the signed sizes and hashes.

`/auth/root` contains the (new set of) root keys, the repository maintainers
("targets") keys, the `unverified` delegation key, and the snapshot and
timestamp keys (the last three being possibly the same). It's signed by the root
keys. Keys (including root keys) are revoked simply by removing them from the
set. The file should _still_ be signed by revoked keys, though, to allow update
of clients lagging behind.

`/auth/keys/author1-email` contains the public key for author1; the email is
used as keyid for this package maintainer's key. When delegating, there should
be a warning if it doesn't match the `maintainer` field of the package. Once the
author is verified, this is signed by repository maintainers.

`/auth/delegates/packages/pkgname` delegates ownership on versions of package
`pkgname`. The file contains version constraints associated with keyids. It may
be signed directly by repository maintainers (which is only valid if the key
itself is also signed), or, by default, will be unsigned on the public git, and
automatically signed on the http server by the `unverified` key.

`/auth/delegates/maintainer-id` contains hashes of verified delegations by a
given maintainer; this is to make sure none can be removed without re-signing by
the related repository maintainer. This is mandatory for all repository
maintainers.

> TODO: this is needed, but it duplicates signatures within
> `/auth/delegates/packages/pkgname` files ; do we keep both ? The latter may be
> enough...

The following files are not part of the public git, they should be generated and
served on the http repository:

`/auth/snapshot` contains the sizes and hashes of all git-controlled files in
`/auth`, and of package `signature` files. Signed by the `snapshot` key,
protects against mix-and-match attacks.

`/auth/timestamp` contains the size and hash of `/auth/snapshot`: used to poll
for updates, and to securely download `/auth/snapshot`, which may be big: the
timestamp file itself may have a small upper size bound.

This differs significantly from TUF. This is motivated by a couple reasons:
- TUF provides a mechanism for delegation, but it's both heavier and not
  expressive enough for what we wanted -- delegate to packages directly.
- We split in lots more files, and per-package ones, to fit with and nicely
  extend the git-based workflow that made the success of OPAM. The original TUF
  would have big json files signing for a lot of files, and likely to conflict.
  Both packagers and repository maintainers should be able to safely work
  concurrently without issue.
- The file formats are not decided yet, but we are considering using the
  [opam format][opam-format] rather than json, both for consistency and better
  readability.

> hannes says: the main difference is whether to have an individual file for
> each package name delegation, or a single. another is whether for each package
> _name_ and _version_ or for each package _name_ such a delegation exists. an
> attacker might remove some of those delegations, undetected (if between GitHub
> and snapshot bot). but single files do not scale (merge conflicts, etc.). if
> there is no delegation for a package, only RM are legible to sign that
> package, thus it doesn't exist. doesn't sound like a huge attack surface.
> also: the signing bot has a previous repo, and some linearity condition that
> it won't remove any packages or delegations (only modify them if properly
> signed by a RM)

> > Louis: Delegation should be for a package name: otherwise, another
> maintainer could add new versions. I'm not sure I get what you mean about
> undelegated packages -- the signing bot can sign submitted delegations for
> them ?

> On single files: if there is one per keyid / maintainer, the conflict issue is
> limited (although one could want to do a batch of PRs signed with the same
> key). Multiple files seems much nicer to work with, but I am starting to think
> they may not be as secure.

### `opam init` and `update` scenario

On `init`, the client would first fetch the `/auth/root` file (with a
file size upper bound), check its signature against its built-in root public keys
(or user-supplied, if any, for non-official repositories), and register the keys
it contains -- including new root keys, and revoking keys that wouldn't appear
anymore.

By "download safely", we mean download with a known size, aborting if it goes
above (avoiding infinite datastream attacks), and checking against the known
signed hash before making the file visible to OPAM. Some more precautions may be
taken, to avoid infinitely-slow-download attacks.

On subsequent updates:
 1. `timestamp` is downloaded (with a small upper size bound) and its
    signature verified. If it's older than a threshold, abort (someone is
    stalling updates!)
 2. The timestamp file informs us whether `snapshot` has changed.
    Re-download it safely if necessary, check its signature against the known
    snapshot key.
 3. If `root` has changed, safely download and verify it, update the main
    keys, and start over.
 4. Safely download all new or changed files according to `snapshot`
    (and remove deleted ones), to get a consistent and verified image of
    `/auth` and `signature` files.
 5. Verify all (changed ?) `signature` files.
 6. Safely download all package and compiler files.

> hannes says: 5/6 need to verify the `opam` files before `opam` uses
> them for processing.  otherwise unsigned information might be used.

> > Louis: yes, 6 uses the signed info from the signature file to safely get the
> `opam` file and consorts.

Alternatively, replace 4. by "Safely download bundle.tar.gz", and then only do
the verifications (discarding extra files).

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

> hannes says: first stick to the current update mechanism of packages, later we
> can still improve this!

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
* If there is an existing delegation (signed or not), this will require manual
  intervention from the repository managers, and the pull-request message should
  be explicit about it (also the user needs to specify if the PR should contain
  an addition or a replacement for the delegation). In case of a verified
  delegation, this needs re-signing by repository maintainers, in case of an
  unverified one, whether and how to allow it is undecided.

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


[tuf]: http://theupdateframework.com/
[python-tuf]: http://www.python.org/dev/peps/pep-0458/
[ruby-tuf]: https://corner.squareup.com/2013/12/securing-rubygems-with-tuf-part-1.html
[haskell-tuf]: http://www.well-typed.com/blog/2015/04/improving-hackage-security/
[thandy]: http://google-opensource.blogspot.jp/2009/03/thandy-secure-update-for-tor.html
[nocrypto]: http://opam.ocaml.org/packages/nocrypto/nocrypto.0.3.1/
[tuf-tests]: https://github.com/theupdateframework/tuf/tree/develop/tests
[tuf-spec]: https://raw.githubusercontent.com/theupdateframework/tuf/develop/docs/tuf-spec.txt
[tuf-spec-priorities]: https://github.com/theupdateframework/tuf/blob/e034be2687fa4eacc6c05ffff8a0d8a387eb3d20/docs/tuf-spec.txt#L632
[opam-format]: https://opam.ocaml.org/doc/Manual.html#Generalfileformat
