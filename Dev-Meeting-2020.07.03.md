# Agenda
  
- Review last week's blockers
  - (none)
- Windows support review
- Spec Review
  * Lock file spec
  * Depext spec
  * Compiler spec
- Discussion
  * Release scheduling

# Notes

Present: @rjbou @avsm @dra27 @altgr @emillon. 

## Windows support:

- @AltGr: mini hackathon last year really helped. We should do that again. @avsm @dra27 in agreement, but just no idea when due to the COVID-19 situation!  Would a virtual one work?
- @dra27 "opam on Windows - getting over the line" presentation starts.
- Had some ideas over where we were _vs_ last year. The problem that Windows exposes is a huge number of choices. There are 4 officially supported OCaml distributions (MSVC, mingw-w64, Cygwin, LXSS/WSL), and the PE compilers exist in both i686 and x86_64 variants.
- Right now, opam's build environment is the PATH, and on Windows there is the option of WinSDK, Cygwin, MSYS2 and WSL.  It is unusual for software to install anything into Windows' system paths, and there is no universally blessed package manager. @avsm does the new Windows package manager change things? @dra27: it adds more choices, and is a "competitor" to choccy.  The Windows manager looks more geared towards application distribution, and there appear to be no dependencies between packages.  It appears to be a repository of "setup instructions" for binary packages, which is quite different from opam's source based approach.
- Default shell on Windows also varies: cmd, Powershell, Cygwin, MSYS2, WSL.  MSYS2 patches tend to be C header style patches and there are a lot of them. MSYS2 is very reactive to patches in terms of including them.  WSL is largely a cross compiler.
- These choices already exist in Unix, but they are internalised and ignored! @avsm: and if we do a dedicated Windows release, then it will benefit the sprawl of Linux/macOS compiler options as well.
- Windows needs:
  * Switch invariants (in 2.1)
  * depext lifting to availability (in 2.1)
  * Explicit dependencies
  * Package parameters
  * Layered switches
  * Build environments - encapsulation of where you are going to build these packages.
- @avsm flexdll: can we bundle it into OCaml itself? @dra27: it is used by other projects and fixes a specific shortcoming of Windows (unable to look for previously loaded symbols in shared libraries).
- explicit dependencies: explicitly specify one that has to be added by the user (e.g. do not select flambda by default ever, unless asked with a switch create). @emillon: this looks like the "do not select beta versions" feature as well. @altgr: there might be problems with solving where you need intermediate steps to reach them. @dra27: dont think this will be the case; it just needs to be specified explicitly rather than searched for. @Altgr: need to carefully consider the impact of state reloading on performance here.
- @dra27 we would gate this at opam-repository level. @avsm: very useful to have a flag for these elevated packages that 
- @avsm: can we remove depopts and make that `{optional}` as a dependency annotation. @dra27: yes can make this dual to `{explicit}`. @altgr: if you specify a depopt with a version constraint, then it makes the results of the solver confusing for the user.  @emillon: activate optional things depending on a number of depopts, and this is a real problem. @avsm: we used that in mirage, and its a user nightmare -- been migrating away to a set of opam packages with a single depopt instead.
- @dra27 on windows, we can use explicit dependencies to select exactly which compiler is needed. @avsm this is also useful for (e.g. beta compiler selection) and explicit toolchain selection on macOS xcode-select.  Useful beyond just Windows.

- package parameters: pass through options to opam packages and persist them around reinstall. we delete hundreds of ocaml-variants packages when this is done.  @altgr .config files are currently transient, so do we need a new one? @dra27 it is possible to feed through values fairly easily, so the implementation is easier than expected. this also helps metacaml become a "real" opam package.  @altgr: we need to be careful if installing a package which is in conflict with the system, and the parameters error message need to be much clearer.

- @avsm why cant we just have a base-flambda package to detect and conflict against flambda?  we could make conf-flambda depend on ocaml with the `post` flag, but it might make ocaml recompile.  consensus: we could just add a base-flambda.

- depext lifting: has been done in 2.1 and is important for windows support. This one is quick and easy.

- Layered switches: not a critical feature for Windows, but very useful for tools bootstrap. 
- @avsm When we install an opam plugin, it is installed to a shared bin area. Could we use this to build isolated switch support?  @emillon @dra27 @avsm to investigate as part of opam 2.2

- @dra27 build environments: run everything in the system build environment with a sandbox. Generalise this feature into running a different Cygwin envioronment and indeed even a Docker container. Need to separate artefact extraction from build environments. @altgr could super sandbox to find missing implicit dependencies.  @dra27 could have different backends a bit like the current repo backends, but need to be careful not to turn them into the lowest common denominator and make the common case (localhost) slower.

- @emillon can we build the binaries reproducibly on windows? @dra27 should be as long as we build the same C compiler. @dra27 this is the relocatable compiler, and not a fully reproducible one (useful for setting up switches faster). 

Consensus:
- @avsm nothing in these features is windows specific. This is awesome!  it will greatly improve the quality of life of opam users across all 
- @altgr we thank @dra27 for making Windows support interesting and exciting!  many of these concepts exist already but are global and specialised to unix (eg bubblewrap) and this generalises this.
- @rjbou also thank you @dra27 and looking forward to working on these.
- @emillon also thank you for the work, and surprised a bit how little it is about windows.