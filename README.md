# CN-LAB

Computer Networks laboratory programs implemented in Python using the built-in `socket` module. This repository contains practical examples of TCP and UDP client-server communication, DNS lookup, and file transfer.

## Programs

| Program | Files | Description | Protocol | Port |
|---|---|---|---|---:|
| DNS Lookup | `first_program_server.py`, `first_program_client.py` | Client sends a domain name to the server and receives its resolved IPv4 address(es). | TCP | 5000 |
| DNS Lookup (alternate filenames) | `dns.server.py`, `dns.client.py` | Alternate filenames for the DNS client-server example. | TCP | 5000 |
| UDP Messaging | `udp_server.py`, `udp_client.py` | Exchanges messages between a UDP client and server. | UDP | 5001 |
| File Transfer | `tcpserver.py`, `tcpclient.py` | Transfers a file from the client to the server over TCP. | TCP | 5001 |

## Requirements

- Python 3
- Two terminal windows for running each client-server pair
- No third-party Python packages are required

## How to Run

Open a terminal in the repository directory. Start the server first, then run its matching client in a second terminal.

### 1. TCP DNS Lookup

**Terminal 1:**
```bash
python first_program_server.py
```

**Terminal 2:**
```bash
python first_program_client.py
```

Enter a domain name when prompted. The server uses Python's system DNS resolver and returns the resolved IPv4 address(es).

### 2. UDP Client-Server Messaging

**Terminal 1:**
```bash
python udp_server.py
```

**Terminal 2:**
```bash
python udp_client.py
```

Enter a message in the client. Enter `exit` to stop the client and server.

### 3. TCP File Transfer

**Terminal 1:**
```bash
python tcpserver.py
```

**Terminal 2:**
```bash
python tcpclient.py
```

When prompted, enter the full path of the file to send. The server creates a `received_files/` directory and saves the received file there.

## Project Structure

```text
CN-LAB/
├── first_program_server.py
├── first_program_client.py
├── dns.server.py
├── dns.client.py
├── udp_server.py
├── udp_client.py
├── tcpserver.py
├── tcpclient.py
├── received_files/       # Created when the TCP file server runs
├── screen shot/          # Lab execution screenshots (add this folder)
└── README.md
```

## Screenshots

Execution screenshots for the DNS lookup, UDP messaging, and TCP file-transfer programs belong in the `screen shot/` folder. The images must be committed to the repository before embedding them here; otherwise GitHub displays broken-image errors.

<!-- Add screenshot image links here after the files in screen shot/ are pushed to GitHub. -->

## Notes

- The examples use `127.0.0.1` for local testing.
- To communicate between different computers, change the client `HOST` value to the server computer's reachable IPv4 address and allow the relevant port through the firewall.
- The UDP example and TCP file-transfer example both use port `5001`. Do not run both servers simultaneously on the same address and port.
- The TCP file-transfer server listens on all network interfaces (`0.0.0.0`). Use it only on trusted networks and do not expose it directly to the public internet.
- These programs are educational lab examples, not production-ready network services.
