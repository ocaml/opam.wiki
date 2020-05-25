## From a release

The binary is already present in [release](page) and available from
`install.sh` script. If your opam root is not in the usual location `~/.opam`,
set the `OPAMROOT` environment variable.

```
sh <(curl -sL https://raw.githubusercontent.com/ocaml/opam/master/shell/install.sh) --dev --backup
```

If you want to test not the last prerelease, change master with the wanted version.

### Cleaning

Install script permits to restore backuped opam binary and opam root. The
previous version was given on the previous command, if lost, you can find it in
backuped directory name that is in the name `<opamroot>.<version>`.

```
sh <(curl -sL https://raw.githubusercontent.com/ocaml/opam/master/shell/install.sh) --restore <version>
```


## From sources

You can use you already installed opam. To not swamp your already present
switches, we will create a new one, install opam, and do a backup of you opam
root.

```
$ opam sw cr test_opam --empty # or choose your prefered compiler
$ eval $(opam env) # if no shell_hook enabled
$ opam pin git+https://github.com/ocaml/opam
$ cp <opamroot>/lib/opam-devel/opam <prefix>
$ chmod +x <prefix>/opam
$ cp -R <opamroot> <opamroot>.backup
```

If you don't want to use you current installed opam root, you can follow
`opam-devel` post-install message and make an alias with a fresh opam root.

```
$ alias opam2="OPAMROOT=~/.opam2 <opamroot>/lib/opam-devel/opam"
```

### From a PR

It is the same process than from sources, but you need pin the pull request branch.

```
$ opam pin git+https://github.com/ocaml/opam#pull/<PR_ID>/head
```

### Cleaning

Your new opam root is no more needed, you can recover the backup, and remove the
newly created switch.

```
$ rm -r <opamroot>
$ cp -r <opamroot>.backup <opamroot>
$ opam switch remove test_opam
```

