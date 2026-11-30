# Tic-Tac-Toe

A two-player tic-tac-toe game with a Java Swing board, played over a TCP socket on port **12345**.

## Features

- 3×3 button grid
- One process acts as the server (X); the other is the client (O) and is prompted for the server IP address
- Moves are sent to the opponent over the socket
- Win detection for rows, columns, and diagonals, plus a draw when the board is full

Both players need to be able to reach port 12345 on the server machine (same computer or a reachable network host).

## Tech stack

- Java
- Swing for the window
- `java.net.ServerSocket` / `Socket` for networking

There is no Maven or Gradle build file. The IntelliJ module file is `tic-tac-toe.iml`.

## Getting started

Compile once, then start the server first and the client second.

```bash
javac -d out src/TicTacToe.java

# Terminal 1 — host
java -cp out TicTacToe server

# Terminal 2 — join (enter the server IP when prompted; use 127.0.0.1 on one machine)
java -cp out TicTacToe
```

## Project structure

```text
src/TicTacToe.java
```

## Author

Jerwin A. Carreon (https://github.com/jer-hub)
