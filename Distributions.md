This page tracks the state of binary packaging of OPAM on upstream
distributions. If you do package up OPAM for your various OS, please feel free
to add it below, and mail <opam-devel@lists.ocaml.org> to let us know.

The pages/files linked are the ones that give the best overview of the available
versions.

[This page][Pkgs_org_search] may be used to get an up-to-date overview of
official packages on most Linux distributions.

### Official distribution packages

| Distribution                | Latest OPAM    | Maintainer                   | Notes |
|-----------------------------|-------------   |------------------------------|-------|
| Debian Linux (8,jessie)     | 1.2.0          | Mehdi Dogguy                 | [Package search][Deb_pkgs]
| Debian Linux (9,stretch)    | 1.2.2          | Mehdi Dogguy                 | [Package search][Deb_pkgs]
| Debian Linux (10,buster)    | 1.2.2          | Mehdi Dogguy                 | [Package search][Deb_pkgs]
| Debian Linux (unstable, sid) | 2.0.0          | Mehdi Dogguy                 | [Package search][Deb_pkgs]
| Ubuntu Linux (14.04,trusty) | 1.1.1          | -                            | [Package search][Ubuntu_pkgs] - bwrap unavailable
| Ubuntu Linux (16.04,xenial) | 1.2.2          | -                            | [Package search][Ubuntu_pkgs] - bwrap unavailable
| Ubuntu Linux (17.04,artful) | 1.2.2          | -                            | [Package search][Ubuntu_pkgs]
| Ubuntu Linux (18.04,bionic) | 1.2.2          | Anil Madhavapeddy (@avsm)    | [ppa post](https://discuss.ocaml.org/t/opam-2-0-experimental-ppas/2446)
| Homebrew (MacOS X)          | 2.0.0              | Anil Madhavapeddy (@avsm)    |
| Macports (MacOS X)          | 2.0.0          | Perry E. Metzger (@pmetzger) | [Package definition][MP_rule]
| Arch Linux                  | 1.1.1/2.0.0    | Vincent Bernardoff (@vbmithr), Pieter Goetschalckx (@314eter)| [Package search][Arch_pkgs]
| Mageia Linux (cauldron)     | 2.0.0          | David Geiger (@david_david)  | [Package definition][Mageia_rule]
| NixOS                       | 1.2.2/2.0.0    | Henry Till                   | [Package definitions][Nix_rules]
| Gnu Guix                    | 2.0.4          | -                            | [Package definition][Guix_rule]
| FreeBSD                     | 2.0.3          | Hannes Mehnert (@hannesm)    | [Package search][FreeBSD_pkgs]
| OpenBSD                     | 1.2.2          | Anil Madhavapeddy (@avsm)    | [Package page][OpenBSD_pkg]
| Fedora 27 +                 | 2.0.0          | Ben Rosser (@TC01)           | [Package page][Fedora_pkg]

### Other

| Distribution                | Latest OPAM | Maintainer                         | Notes |
|-----------------------------|-------------|------------------------------------|-------|
| Ubuntu Linux (PPA)          | 2.0.0       | Anil Madhavapeddy (@avsm)          | [Anil's official OPAM PPA][PPA] [Travis] and [discuss post](https://discuss.ocaml.org/t/opam-2-0-experimental-ppas/2446) 
| Exherbo Linux               | 1.1.1       | Nicolas Braud-Santoni (@nbraud) (?)| [Package page][Exherbo_pkg] (_ocaml-unofficial_)
| CentOS (6,7)                | -           | Anil Madhavapeddy (@avsm)          |
| OpenSuse                    | -           | Anil Madhavapeddy (@avsm)          |
| Windows                     | -           | David Allsopp (@dra27)             | [MinGW repo][MinGW_repo] - Andreas Hauptmann (@fdopen)



If you can't find latest version packages for your distribution here, see
[the OPAM installation page][OPAM_install] for binaries or building from source.

[Docker containers][Docker_containers] for severals distributions and OCaml compiler versions are also available.

[Arch_pkgs]: https://aur.archlinux.org/packages/?O=0&C=0&SeB=nd&K=opam&outdated=&SB=n&SO=a&PP=50&do_Search=Go
[Deb_pkgs]: https://packages.debian.org/search?keywords=opam&searchon=names&suite=all&section=all
[Docker_containers]: http://hub.docker.com/r/ocaml/opam
[Exherbo_pkg]: http://git.exherbo.org/summer/packages/dev-ocaml/opam/index.html
[Fedora_pkg]: https://apps.fedoraproject.org/packages/opam
[FreeBSD_pkgs]: http://www.freebsd.org/cgi/ports.cgi?query=opam&stype=all
[Freshports_aspcud]: http://www.freshports.org/math/aspcud/
[HB_aspcud_rule]: https://github.com/Homebrew/homebrew/blob/master/Library/Formula/aspcud.rb
[MP_rule]: https://github.com/macports/macports-ports/blob/master/sysutils/opam/Portfile
[Mageia_rule]: http://svnweb.mageia.org/packages/cauldron/opam/current/SPECS/opam.spec?view=markup
[MinGW_repo]: https://github.com/fdopen/opam-repository-mingw
[Nix_rules]: https://github.com/NixOS/nixpkgs/tree/master/pkgs/development/tools/ocaml/opam
[Guix_rule]: https://git.savannah.gnu.org/cgit/guix.git/tree/gnu/packages/ocaml.scm#n428
[OPAM_install]: https://opam.ocaml.org/doc/Install.html
[OpenBSD_pkg]: http://ports.su/sysutils/opam,-main
[OpenSUSE_aspcud]: https://build.opensuse.org/package/show/home:ocaml/aspcud
[OpenSUSE_page]: https://build.opensuse.org/package/show/home:ocaml/opam
[PPA]: https://launchpad.net/~avsm
[Pkgs_org_search]: http://pkgs.org/search/opam
[Travis]: http://anil.recoil.org/2013/09/30/travis-and-ocaml.html
[Ubuntu_bug]: https://bugs.launchpad.net/ubuntu/+source/opam/+bug/1401346
[Ubuntu_pkgs]: http://packages.ubuntu.com/search?keywords=opam&searchon=names&suite=all&section=all