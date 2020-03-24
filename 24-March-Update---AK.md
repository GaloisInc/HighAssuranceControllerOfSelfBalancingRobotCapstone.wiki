###  continuing on from [documentation](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/Issue%20%231%20%20-%20Documentation.pdf)

## Replacing the Bluetooth Telemetry for MKR1010 board:
1. Attempted to use HTTP communication to write data directly to Apache2 Server, and store in SQL
   1. HTTP string is too long, significantly slowed down processor, and caused hang ups while running
2. Went with basic TCP communication with [Rust TCPStream program](https://github.com/Artem1199/otis-tcp/tree/213521e0492a6fb77247b8a0346dc709985c218d)
   1. Had to create encoding on the Arduino side, and decoding on Rust side to reduce data size to 8 bytes
   2. Data is saved to `mySQL` using `diesel-rs`
3. Created website for [data visualization and history using PHP+Javascript](https://github.com/Artem1199/otis-server/tree/877480ccca7800e239a00ceae3cd2cd914affcdc)
   1. Data can either be displayed as a livestream from the Arduino whenever the robot is running
   2. Data can also be saved and viewed in a later time.
4. Bought cheap domain for our website: otisData.xyz/live.php
![Front Page](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/25-March/frontpage.png)
![History Page](https://github.com/GaloisInc/HighAssuranceControllerOfSelfBalancingRobotCapstone/blob/master/docs/25-March/history.png)
5. 