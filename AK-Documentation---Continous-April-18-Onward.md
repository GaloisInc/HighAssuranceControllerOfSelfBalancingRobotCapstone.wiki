## April 24th
1. The robot is working pretty well, but now I have to figure out a way to get the PID to interact with the motors properly.
![](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/25-March/built%20robot.jpg)

## April 23rd
1. Worked on mounting MKR1010 board and MPU6050 board ontop of robot.  Mostly wiring.
2. Hotglue isn't good enough to hold the robot.  Robot fell apart when trying to move batteries.  Hotglued again for now.
3. Adafruit motor shield required 4 connections, SCL, SDA, 5V, and GND.  (For some reason it won't work w/o the 5v).  The default I2C address is 0x60.

## April 22nd
### Acquired New Robot Parts:
![](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/25-March/Robot_Parts.jpg)
1. Will have to focus on completing robot and work in Lustre->Rust conversion later.

### Running PID without terminal in/output pt.2
1. So I want to hijack `init` to create the `Compute` struct and initialize it, then return the struct.
   1. I don't care about a result, because Arduino does can't do anything with it.
2. Use (1.0,2.0,...,7.0) to create an equivalent `Input` type.

### Side Notes
1. [Rust Result](https://doc.rust-lang.org/stable/rust-by-example/error/result.html) is a richer version of options, which has 2 options either Ok(T), an element T was found, or Err(E), an error was found.
   1. Enums, Options: Options are either Some or None.  This can be dealt with match for example
   2. `Some(c) => c.to_string(), //if something found, then convert c to string`
   3. `None => "Error not found".to_string() //Don't find it, then have an alternative response.`
2. So returning `Result<Self, String>` returns either the struct itself if everything is OK or an error string with an error message if there was a failure.  Similar to LabVIEW passing through an error.  With the result you have to use a `match` to distinguish between the Ok or the Err.
3. [try!](https://doc.rust-lang.org/1.9.0/std/macro.try!.html) Helper macro for unwrapping `Result` values, will return Err if error occurs in the function call.

## April 21st
1. Need a way to run two separate libraries at once under 1 testbench.  Each library has its own TOML file and in/out method.
Lus generated PID breakdown
1. `main` runs `clap_and_run()`
2. `clap_and_run()` checks for command line args like `--help` or `--limit`, etc. to run individual functions.
3. `limit` seems to be working exactly as expected.
   1. Anything above 1k is set to 1k, anything below -1k is set to -1k
4. `run()` method of each function:
   1. Runs `InputReader::mk()` create an InputReader
   2. Runs read_init using the reader mut and checks for errors
   3. Then invokes read_next on a loop
5. `InputReader`: creates a buffer `with_capacity(100)`, and a `stdin()` input.
6. `read_input()`: `InputReader` data, separates out the values in the commas, checks for "exit" or "quit", places values in a `vec`, returns the `vec`
7. `read_init()`: runs `read_input` to get vec, then runs `::init` on the inputs to get initial state
8. `read_next()`: runs `self.next` on inputs to get next state.
9. `self::init`: Creates structure with initial values, computes initial states, returns the initial state.
10. `self.next`: Takes input values, computes next state 
11. Trait `Sized`, a trait that all systems must implement, including Input, Output, input_of, init, next, read_init, read next, etc.. 
12. `Compute()` requires an `Input` type input, Input type is created using `input_of`
13. `impl`, implement are trait called `Sys`, which has various types and functions.
    1. `pub trait` simply gives a basic overview of the functions and types
    2. `impl Sys for xxxxxx` describes details specific to each class.
### Running PID without terminal in/output
1. Create 
1. Run `self::init` to initialize PID and run 1st calculation.
2. Run `self.next` each time a view value needs to be computed.
3. Compute init will call Compute_calc init.
4. Preferrable we modify `init` and `next` to be used without a `Self::Input` input, but with a function input.

### Side Notes:
1. `cargo build --bins` to build binaries, `./target/debug/Compute_implem` to run the binary, use --XXXX to run specific function.
2. `Compute()` runs `Compute_calc` to account for time Sampling intervals
3. `limit()` limits the output between -1k to 1k
4. Need to implement wrap-to-pi in lustre

### Tasks
1. Update submodules to include TCP, Webserver, and Arduino
2. Continue finding way to run lus generated PID w/o `stdin` `stdout` transactions.

## April 18th
### Building Lustre
1. Using OPAM makes this process much easier.
2. Ran into the following error: 
`fatal: No names found, cannot describe anything.`
This seems like an issue related to git.  Forked my own copy of Kind2, and fixed my --prefix=<path> seemed to resolve the issue.
### Rust Testbench
1. Need to create a rust testbench for comparing the Lustre generated PID with the PID written in Rust.
2. Rust has a few ways to write tests, first, the library is recommended to be initialized with:
`cargo new NAME --lib`
3. Had an issue with `try!` causing rust compile fails.  Removed `edition = "2018"` from the toml file resolved this.
4. 