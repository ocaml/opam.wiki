This page tracks the state of binary packaging of OPAM on upstream
distributions. If you do package up OPAM for your various OS, please feel free
to add it below, and mail <opam-devel@lists.ocaml.org> to let us know.

The pages/files linked are the ones that give the best overview of the available
versions.

[This page][Pkgs_org_search] may be used to get an up-to-date overview of
official packages on most Linux distributions.

### Official distribution packages

| Distribution | Latest OPAM | Maintainer | Solver | Notes |
|--------------|-------------|------------|--------|-------|
| Debian Linux (8,jessie) | 1.2.0 | Mehdi Dogguy | aspcud recommended, packup available | [Package search][Deb_pkgs]
| Ubuntu Linux (14.04,trusty) | 1.1.1  | | aspcud recommended, packup available | [Package search][Ubuntu_pkgs]
| Ubuntu Linux (14.10,utopic) | 1.1.1 **[BROKEN][Ubuntu_bug]** | | aspcud recommended, packup available | [Package search][Ubuntu_pkgs]
| Ubuntu Linux (15.04,vivid)  | 1.2.0 | | aspcud recommended, packup available | [Package search][Ubuntu_pkgs]
| Ubuntu Linux (16.04,xenial)  | 1.2.2 | | aspcud recommended, packup available | [Package search][Ubuntu_pkgs]
| Homebrew (MacOS X) | 1.2.2 | Anil Madhavapeddy (@avsm) | [aspcud][HB_aspcud_rule] recommended | [Package definition][HB_rule]
| Macports (MacOS X) | 1.2.0 | | none | [Package definition][MP_rule] _wrong homepage_
| Arch Linux | 1.2.0 | Vincent Bernardoff (@vbmithr) | aspcud mandatory | [Package search][Arch_pkgs]
| Mageia Linux | 1.1.0 | | none | [Package definition][Mageia_rule]
| NixOS | 1.2.0 | Malcolm Matalka (@orbitz) | none | [Package definitions][Nix_rules]
| FreeBSD | 1.1.1 | Vsevolod Stakhov | aspcud [available][Freshports_aspcud] | [Package search][FreeBSD_pkgs]
| OpenBSD | 1.2.2 | Christopher Zimmerman | none | [Package page][OpenBSD_pkg]

### Other

| Distribution | Latest OPAM | Maintainer | Solver | Notes |
|--------------|-------------|------------|--------|-------|
| Ubuntu Linux (PPA) | 1.2.2  | Anil Madhavapeddy (@avsm)| aspcud recommended | [Anil's official OPAM PPA][PPA] [Travis]
| Exherbo Linux | 1.1.1 | Nicolas Braud-Santoni (@nbraud) | none | [Package page][Exherbo_pkg] (_ocaml-unofficial_)
| Fedora (18,19,20) | 1.2.0 | Anil Madhavapeddy (@avsm) | aspcud [available][OpenSuse_aspcud] | From [OpenSUSE Build Service][OpenSUSE_page]
| CentOS (6,7) | 1.2.0 | Anil Madhavapeddy (@avsm) | aspcud [available (CentOS 7 only)][OpenSuse_aspcud] | From [OpenSUSE Build Service][OpenSUSE_page]
| Windows | unsupported yet | | | Some positive reports with cygwin


If you can't find latest version packages for your distribution here, see
[the OPAM installation page][OPAM_install] for binaries or building from source.

[Docker containers][Docker_containers] for severals distributions and OCaml compiler versions are also available.

[Pkgs_org_search]: http://pkgs.org/search/opam
[Deb_pkgs]: https://packages.debian.org/search?keywords=opam&searchon=names&suite=all&section=all
[Ubuntu_pkgs]: http://packages.ubuntu.com/search?keywords=opam&searchon=names&suite=all&section=all
[Ubuntu_bug]: https://bugs.launchpad.net/ubuntu/+source/opam/+bug/1401346
[HB_aspcud_rule]: https://github.com/Homebrew/homebrew/blob/master/Library/Formula/aspcud.rb
[HB_rule]: https://github.com/Homebrew/homebrew/blob/master/Library/Formula/opam.rb
[MP_rule]: https://trac.macports.org/browser/trunk/dports/sysutils/opam/Portfile
[Arch_pkgs]: https://aur.archlinux.org/packages/?O=0&C=0&SeB=nd&K=opam&outdated=&SB=n&SO=a&PP=50&do_Search=Go
[Exherbo_pkg]: http://git.exherbo.org/summer/packages/dev-ocaml/opam/index.html
[Mageia_rule]: http://svnweb.mageia.org/packages/cauldron/opam/current/SPECS/opam.spec?view=markup
[Nix_rules]: https://github.com/NixOS/nixpkgs/tree/master/pkgs/development/tools/ocaml/opam
[Freshports_aspcud]: http://www.freshports.org/math/aspcud/
[FreeBSD_pkgs]: http://www.freebsd.org/cgi/ports.cgi?query=opam&stype=all
[OpenBSD_pkg]: http://ports.su/sysutils/opam,-main
[PPA]: https://launchpad.net/~avsm
[Travis]: http://anil.recoil.org/2013/09/30/travis-and-ocaml.html
[OpenSUSE_aspcud]: https://build.opensuse.org/package/show/home:ocaml/aspcud
[OpenSUSE_page]: https://build.opensuse.org/package/show/home:ocaml/opam
[OPAM_install]: https://opam.ocaml.org/doc/Install.html
[Docker_containers]: http://hub.docker.com/r/ocaml/opam