# Casify 

A lightweight **proxy server** built in C++ that sits between a client and a server, forwarding requests and responses transparently.

---

##  Overview

Casify implements a classic three-tier network architecture:

```
Client  ──►  Proxy Server  ──►  Server
        ◄──               ◄──
```

The proxy intercepts client requests, forwards them to the target server, and relays the responses back — enabling use cases like traffic inspection, load balancing, access control, and caching.

---

##  Project Structure

```
Casify/
├── client.cpp       # Client-side code — sends requests through the proxy
├── proxy.cpp        # Core proxy server — forwards traffic between client and server
├── server.cpp       # Target server — handles and responds to forwarded requests
├── client.exe       # Compiled client binary (Windows)
├── proxy.exe        # Compiled proxy binary (Windows)
└── server.exe       # Compiled server binary (Windows)
```

---

##  Prerequisites

- **Windows OS** (pre-compiled `.exe` binaries are included)
- **C++ Compiler** (MSVC / MinGW / g++) — only needed if recompiling from source

---

## Getting Started

### Option 1 — Run Pre-compiled Binaries (Windows)

Open **three separate terminals** and run each component:

**Terminal 1 — Start the Server**
```bash
server.exe
```

**Terminal 2 — Start the Proxy**
```bash
proxy.exe
```

**Terminal 3 — Run the Client**
```bash
client.exe
```

### Option 2 — Build from Source

Compile each file using g++ (MinGW) or MSVC:

```bash
# Using g++ (MinGW)
g++ server.cpp -o server.exe -lws2_32
g++ proxy.cpp  -o proxy.exe  -lws2_32
g++ client.cpp -o client.exe -lws2_32
```

Or using MSVC:
```bash
cl server.cpp /link ws2_32.lib
cl proxy.cpp  /link ws2_32.lib
cl client.cpp /link ws2_32.lib
```

---

##  How It Works

1. **Server** starts and listens on a designated port for incoming connections.
2. **Proxy** starts and listens for client connections; when a request arrives it forwards it to the server and pipes the response back.
3. **Client** connects to the proxy (not directly to the server) and sends requests — the proxy handles the rest transparently.

---

##  Technologies Used

| Component | Details |
|-----------|---------|
| Language  | C++ |
| Platform  | Windows |
| Networking | Winsock2 (`ws2_32`) |
| Paradigm  | Socket programming |

---

