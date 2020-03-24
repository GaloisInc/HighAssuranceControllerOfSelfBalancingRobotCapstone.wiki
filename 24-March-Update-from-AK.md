###  This is a continuation of [Issue #1 - Documentation](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/Issue%20%231%20%20-%20Documentation.pdf)
* Note1: Checkout [project schedule](https://docs.google.com/spreadsheets/d/1vF9m_HkNkpC9Qgtnrohm9P0aqUPiy50WmbQA7P8BSLw/edit?usp=sharing) for entire project overview
* Note2: These are only the tasks completed by Artem K
### Replacing the Bluetooth Telemetry for MKR1010 board:
1. Attempted to use HTTP communication to write data directly to Apache2 Server, and store in SQL
   1. HTTP string is too long, significantly slowed down the processor, and caused hang ups while running
2. Went with basic TCP communication with [Rust TCPStream program](https://github.com/Artem1199/otis-tcp/tree/213521e0492a6fb77247b8a0346dc709985c218d)
   1. Had to create encoding on the Arduino side, and decoding on Rust side to reduce data size to 8 bytes
   2. Data is saved to `mySQL` using `diesel-rs`
3. Created website for [data visualization and history using PHP+Javascript](https://github.com/Artem1199/otis-server/tree/877480ccca7800e239a00ceae3cd2cd914affcdc)
   1. Data can either be displayed as a livestream from the Arduino whenever the robot is running
   2. Data can also be saved and viewed in a later time.
4. Bought cheap domain for our website: [otisdata.xyz/live.php](http://otisdata.xyz/live.php)
![Front Page](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/25-March/frontpage.png)
![History Page](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/25-March/history.png)
5. As of now:
   1. Robot runs using [Rust generated PID controller](https://github.com/Artem1199/otis-arduino/tree/master/otis_twip/Rust-Cortex-M-PID/pidControl)
   2. Robot can run for hours without hanging up
   3. Robot has telemetry with webserver
   4. Data history and visualization is working
### Embedded Rust Generation with Lustre

1. Installed Kind2 and generated Rust Code tested, `u_0` input
2. Started researching various methods of generating [Lustre code from Simulink](https://www.researchgate.net/publication/221655103_From_Simulink_to_SCADELUSTRE_to_TTA_a_layered_approach_for_distributed_embedded_applications):
   1. Simulink Gateway by SCADE (Commercial, not available to us)
   2. [SS2Lus](http://www-verimag.imag.fr/ss2lus.html) (aka Sim2Lus, S2L)
      1. Only works for MatLab Rev 12-13
3. Identified [Ocaml Rust generation program](https://github.com/kind2-mc/kind2/blob/develop/src/lustre/lustreToRust.ml)

Next Steps:
1. Create Lustre PID controller ([currently in progress](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/kind2/lus/pid.lus))
2. Generate Rust PID controller, modify generated PID controller until it works on MKR1010
   1. Note necessary modifications
3. Apply modifications to Kind2 LustreToRust file

Potential Issues:
1. Ran into issues using `structs` in Rust when attempting the first PID implementations with C++.  Will deal with this issue in Next Step 2

### Appendix
* [Weekly Meetings Notes](https://github.com/Artem1199/ECE-HACoSR2/wiki/Meeting-Agenda-&-Notes)
* Detailed Project Schedule with Task Completion Tracking: [Project Schedule Status](https://docs.google.com/spreadsheets/d/1vF9m_HkNkpC9Qgtnrohm9P0aqUPiy50WmbQA7P8BSLw/edit?usp=sharing)