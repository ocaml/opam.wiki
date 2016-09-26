This document is intended to keep record of the feedback, ideas and useful workflows that come from testers of the opam 2.0 preview release (alpha4), as well as suggestions to improve these workflows

### npm-like workflow

Quoting the example "npm-like" workflow from the OCaml Workshop presentation, if you wanted to compile some package using a local switch with all its dependencies, you could do:

```
# from project source root
opam switch create ./ <compiler>     # e.g. "4.03.0"
opam pin add <project-name> .
opam install <project-name> --inplace-build
```

Then rebuild with `opam upgrade <project-name> --inplace-build`.
