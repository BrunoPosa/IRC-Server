# IRC Server — Event-Driven Network Server in C++17

**Short summary**  
A fully functional IRC server written in **C++17**, built around a single non-blocking event loop using `poll()`. The project focuses on correctness, explicit resource limits, and clean separation of responsibilities, while remaining compatible with real IRC clients such as **irssi** and simple TCP tools like **netcat**.


---

## What this project demonstrates

This project exercises real-world backend and systems fundamentals:

- Event-driven, non-blocking network programming
- Managing hundreds of concurrent clients safely
- Explicit limits on memory, connections, and authentication attempts
- Correct handling of partial reads and writes
- Clean object-oriented design with clear ownership boundaries
- Collaboration through a minimal, well-defined interface


---

## Features

- **Concurrency:** up to **1024** simultaneous client connections
- **I/O model:** single-threaded, non-blocking event loop using `poll()` system call
- **Graceful shutdown:** handles signals (e.g. `SIGINT`) and fatal poll errors cleanly
- **Client compatibility:** works with `irssi` and raw TCP clients (`netcat`)
- **Idle handling:** clients are disconnected after **5 minutes** of inactivity
- **Robust buffering:**
  - Read buffer: `4096` bytes
  - Hard cap: `16384` bytes (connection closed if exceeded)
- **Controlled output:** all outgoing data is sent through a single, centralized `send()` call in the codebase
- **Channel lifecycle:** clean join/leave semantics with proper user notifications

---

## Supported IRC commands

`NICK USER JOIN PART MODE KICK TOPIC INVITE PRIVMSG PING WHO`

Commands are parsed case-insensitively and tolerate partial network reads.

---

## Architecture overview

### Core components

- **Socket**
  - Initializes the listening socket
  - Accepts new connections and sets them to non-blocking mode
  - Owns and closes file descriptors via RAII

- **Server**
  - Owns the main `poll()` event loop
  - Tracks clients and channels
  - Dispatches IRC commands

- **Client**
  - Per-connection state (buffers, authentication, activity tracking)
  - Per-client message delimiter (`\n` or `\r\n`)

- **Channel**
  - Manages members, operators, modes, topic, and limits

---

## Command dispatch

Command handling is decoupled from the core server loop through a small shared interface:

```cpp
typedef struct cmdFunctionParameters {
  std::string               fullMsg;
  std::vector<std::string>  cmdParams;
} t_data;
```

Commands are dispatched via a single entry point:

```dispatchCmd(int fd, const std::string& cmdText);```


Functions are stored in an unordered_map, enabling case-insensitive lookup and easy extensibility without modifying server internals.

## Configuration
A centralized `Config` class defines server-wide constraints:

- Minimum and maximum password length
- Allowed password characters
- Maximum authentication attempts (default: **10**)
- Server name used in welcome messages

All limits are explicit and enforced consistently.

---

## Testing & validation

- Manual testing with **irssi** as the reference client
- Compatibility testing with **netcat**, including partial message sends
- Load testing using a Python client generator (adapted from work by [Armin Kuburas](https://github.com/ArminKuburas))
- Stress testing by pasting the bible in group channels
- Verified clean teardown without leaks and open sockets when clients disconnect

---

## Build & run

### Requirements
- Compiler with C++17 support (eg. gcc)

### Build
```bash
make
```

### Run
```bash
./ircserv <port> <password>
```

Example:
```bash
./ircserv 6667 secretpw
```

---

## Notes on design decisions

- RAII class design of Socket class for unique ownership of sockets, and easy use and cleanup.
- All outgoing writes happen in one place in the code for efficiency.
- Strict buffer and connection limits prevent unbounded memory usage under malformed or slow clients.
- Per-connection message delimiters improve compatibility with both real IRC clients and raw TCP tools.

---

## Credits

Server core and event loop implementation by me.  
IRC command handling implemented by [**Waleed Alnaimi**](https://github.com/Torutu).  
Load testing script adapted from work by [**Armin Kuburas**](https://github.com/ArminKuburas).