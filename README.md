# Mini Redis (v07)

> Fork note: Forked and reformatted by **Priyanshu2750** — this fork will be pushed to https://github.com/Priyanshu2750/Custom-In-Memory-Storage

Mini Redis is a compact, educational Redis-like server implemented in C++ that demonstrates core server concepts: non-blocking TCP I/O, an event loop using poll(), a length-prefixed binary protocol with pipelining, incremental parsing, and a simple in-memory key/value store (GET/SET/DEL).

---

## 📂 Repository Layout

- `07_server.cpp` — full server implementation (single file)
- `07_client.cpp` — minimal client for sending framed commands
- `README.md` — project documentation

---

## ✨ Features

- Single-threaded, event-driven server using **non-blocking sockets + poll()**
- **Length-prefixed binary protocol** supporting pipelined requests
- Supported commands:
  - `set <key> <value>`
  - `get <key>`
  - `del <key>`
- Per-connection **incoming/outgoing buffers** with incremental parsing
- Clean, readable codebase for **learning and extension**

---

## 📡 Protocol

### Request (binary)

- 4 bytes: total body length (`uint32_t`, little-endian)
- Body:
  - 4 bytes: number of strings (`nstr`)
  - For each string:
    - 4 bytes: length (`uint32_t`)
    - `len` bytes: string data

Example for the command `set k v` (frame layout):

[ total_len ] [ nstr ] [ k_len ] [ k ] [ v_len ] [ v ]

### Response (binary)

- `4 bytes`: total response length = `4 + payload_size`
- `4 bytes`: status code
  - `0` = OK
  - `1` = ERR
  - `2` = NX (not found)
- Payload: optional data (e.g., value for `GET`)

---

## ⚙️ Build & Run

### Requirements

- Linux / WSL (uses POSIX APIs: `poll.h`, `fcntl`, `unistd`)
- g++ (C++11 or higher)

### Build

Use g++ (C++11 or newer):

```bash
g++ -std=c++11 -O2 -o server 07_server.cpp
g++ -std=c++11 -O2 -o client 07_client.cpp
```

### Run

Start the server, then the client in a separate terminal:

```bash
./server
./client
```

---

## 🛠 How It Works

### Connection Handling

- Non-blocking listening socket
- Each client assigned a `Conn` object (file descriptor and buffers)

### Event Loop

- `poll()` waits for socket readiness
- Accept new clients, call `handle_read` / `handle_write`

### Parsing & Buffers

- Incoming bytes appended to buffer
- `try_one_request()` ensures full frame, parses via `parse_req()`
- Supports **pipelining** (multiple requests queued)

### Command execution

- Supported commands: `set <key> <value>`, `get <key>`, `del <key>`
- Storage: in-memory `std::map<std::string, std::string>`
- Responses are constructed with the internal `make_response()` helper

### Non-blocking writes

- The server writes as much as the socket accepts and keeps remaining data in an outgoing buffer; connection flags are adjusted when data is pending.

---

## Limitations

- POSIX-only (use WSL for Windows)
- Single-threaded — limited concurrency
- No persistence — data lost on restart
- Minimal input validation (bounded by `k_max_msg`)
- Uses `std::map` — not optimized for very high throughput

---

## Possible improvements

- Replace `poll()` with `epoll`/`kqueue` for better scaling
- Add persistence (AOF or RDB-style snapshots)
- Support TTLs, data types (lists, sets) and more commands
- Add connection timeouts, quotas, and better input validation
- Add unit and integration tests
- Port to Windows (Winsock / IOCP) if needed

---

If you'd like, I can also:

- add a short CONTRIBUTING.md describing how you copied and will maintain this fork
- create a small example showing a framed `set` and `get` message exchanged with the server

(This README was reformatted to remove stray placeholder text and to provide clearer build/run instructions.)
