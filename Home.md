# The Alire project

A package manager for the Ada language.

# Glossary

Current meaning of terms that appear in the documentation and codebase.

* Index: The collection of packaged projects. All `alire-index-*.ads` files.
* Package: An Ada package.
* Project: An Alire project. Depending on context:
  * The name (and primary key) with which a bunch of software is packaged into Alire (e.g. `alr get <project>`)
  * Everything that is fetched by `alr` to use a project (the contents in the folder resulting from e.g. `alr get`, or in a downloaded dependency -- See also "session"). Should be a mirror of a remote repository or zip file (any supported origin).
folder).
* Project file: A GPR project file within a project. A project may contain many of these (`alr show`).
* Sandbox: A folder containing several projects, either dependencies of one another or not. What would be a Python virtualenv. NOT YET IMPLEMENTED.
* Session: A folder that `alr` recognizes as containing a project (and its dependencies). Either the result of `alr get` or `alr init`. Akin to a local crate in Rust (I think). Contains a top-level `alire` folder with all alr metadata: 
  * Project description/dependency file (`alr_deps.ads`) 
  * Aggregate GPR project for building (`alr_build.gpr`)
  * A folder containing dependencies (`cache/projects`) and session-specific data (`cache/session`).