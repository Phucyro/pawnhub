![PawnHub](Qt_UI/MainMenu/pawnhub_banner_original-size.png)

# PawnHub

LAN multiplayer chess in C++: one server, a Qt client and an ncurses client.

## What it does

- Chess over a local network: a server accepts clients over TCP (port 9797) and runs the games.
- Two clients: a Qt GUI (`Qt_UI/MainMenu`, mouse and keyboard) and an ncurses terminal client (moves typed in algebraic notation, e.g. `a2a4`).
- Turn-based and real-time modes, in classic chess and the Alice, Dark and Horde variants.
- User accounts (register and log in), friend list, chat, and per-player statistics with an ELO rating.
- Persistence is flat text files: one file per user in `Database/`, read and written by the server.
- Unit tests for the game logic in `Code/Tests` (CppUnit).

## Stack

- C++17, compiled with g++ (`-Wall -Wextra -Weffc++` and friends)
- POSIX sockets and `std::thread` / pthread for the server and the clients
- Qt 5.9 (Widgets, qmake) for the GUI client
- ncurses 6.1 for the terminal client
- GNU Make; CppUnit for the logic tests

## Run

Build the server and the ncurses client from the repository root:

```sh
make            # builds ./server and ./client, then removes the .o files
```

Start the server first; it prints the machine's hostname and then its log. It must run from the repository root so it finds `Database/`:

```sh
./server
```

Then start a client on any machine on the same LAN. It asks for the server's hostname, then offers login or registration.

ncurses client:

```sh
./client
```

Qt client:

```sh
cd Qt_UI/MainMenu
qmake && make
./MainMenu
```

`make clean` removes object files, `make deepclean` also removes the `server` and `client` binaries.

## Project context

Group project for the course INFO-F-109 (Projet d'Informatique 2) at ULB, academic year 2018–2019, by a team of 7 students. The report (French) and the design diagrams are in `docs/`. The project is archived and not maintained.
