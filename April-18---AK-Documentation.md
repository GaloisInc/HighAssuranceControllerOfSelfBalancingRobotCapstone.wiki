### Building Lustre
1. Using OPAM makes this process much easier.
2. Ran into the following error: 
`fatal: No names found, cannot describe anything.`
This seems like an issue related to git.  Forked my own copy of Kind2, and fixed my --prefix=<path> seemed to resolve the issue.
### Rust Testbench
1. Need to create a rust testbench for comparing the Lustre generated PID with the PID written in Rust.
2. Rust has a few ways to write tests, first the library is recommended to be initialized with:
`cargo new NAME --lib`
3. Had an issue with `try!` causing rust compile fails.  Removed `edition = "2018"` from the toml file resolved this.
4. 