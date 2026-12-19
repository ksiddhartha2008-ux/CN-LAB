# CN-LAB

Computer Networks laboratory programs implemented in Python using the built-in `socket` module. The repository includes TCP client-server communication, UDP messaging, DNS lookup, and TCP file transfer examples.

## Repository Contents

| File | Purpose | Protocol | Port |
|---|---|---|---:|
| `first_program_server.py` | DNS lookup server | TCP | 5000 |
| `first_program_client.py` | DNS lookup client | TCP | 5000 |
| `dns.server.py` | DNS lookup server (alternate filename) | TCP | 5000 |
| `dns.client.py` | DNS lookup client (alternate filename) | TCP | 5000 |
| `udp_server.py` | Receives UDP messages and sends acknowledgements | UDP | 5001 |
| `udp_client.py` | Sends messages to the UDP server | UDP | 5001 |
| `tcpserver.py` | Receives files and saves them in `received_files/` | TCP | 5001 |
| `tcpclient.py` | Sends a selected file to the TCP server | TCP | 5001 |

The `first_program_*.py` and `dns.*.py` files are two filename pairs for the same DNS lookup exercise.

## Requirements

- Python 3
- Two terminal windows for each client-server exercise
- No third-party Python packages are required

## Setup

Clone the repository and open a terminal in its folder:

```bash
git clone https://github.com/ksiddhartha2008-ux/CN-LAB.git
cd CN-LAB
```

Run the server first, then run the matching client in a second terminal.

## 1. TCP DNS Lookup

This exercise sends a domain name from the client to the server. The server uses Python's system DNS resolver to look up IPv4 addresses and returns the result.

**Terminal 1, server:**

```bash
python first_program_server.py
```

**Terminal 2, client:**

```bash
python first_program_client.py
```

Enter a domain name when prompted. The alternate filenames can also be run as a pair:

- Server: `python dns.server.py`
- Client: `python dns.client.py`

## 2. UDP Client-Server Messaging

The UDP client sends a message to the server. The server prints the message and sends an acknowledgement back. Enter `exit` in the client to end the example.

**Terminal 1, server:**

```bash
python udp_server.py
```

**Terminal 2, client:**

```bash
python udp_client.py
```

## 3. TCP File Transfer

The TCP client asks for a file path and sends the selected file to the server. The transfer uses a simple application-level message format:

1. A 2-byte filename length.
2. The UTF-8 encoded filename.
3. An 8-byte file size.
4. The file contents, sent in blocks.

The server reads the exact number of bytes specified and stores the file in the `received_files/` directory. It uses the basename of the received filename so a client-provided directory path is not used as the destination.

**Terminal 1, server:**

```bash
python tcpserver.py
```

**Terminal 2, client:**

```bash
python tcpclient.py
```

When prompted, enter the full path of the file to send. For example, on Windows:

```text
C:\Users\YourName\Documents\sample.pdf
```

The server creates `received_files/` automatically when it starts.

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
├── received_files/       # Created by the TCP file server
├── screen shot/
│   ├── Screenshot 2026-12-07 143445.png
│   ├── Screenshot 2026-12-07 150335.png
│   ├── Screenshot 2026-12-14 144927.png
│   ├── Screenshot 2026-12-19 145918.png
│   ├── Screenshot 2026-12-19 150106.png
│   └── Screenshot 2026-12-19 150227.png
└── README.md
```

## Execution Screenshots

### DNS Lookup

![DNS lookup execution](screen%20shot/Screenshot%202026-12-07%20143445.png)

### UDP Client-Server Communication

![UDP client-server execution](screen%20shot/Screenshot%202026-12-07%20150335.png)

### TCP File Transfer

![TCP file transfer execution](screen%20shot/Screenshot%202026-12-14%20144927.png)

### Additional Lab Execution

| Screenshot 1 | Screenshot 2 | Screenshot 3 |
|---|---|---|
| ![Lab execution 1](screen%20shot/Screenshot%202026-12-19%20145918.png) | ![Lab execution 2](screen%20shot/Screenshot%202026-12-19%20150106.png) | ![Lab execution 3](screen%20shot/Screenshot%202026-12-19%20150227.png) |

## Network and Security Notes

- The clients use `127.0.0.1` for local testing. For communication between different computers, set the client `HOST` value to the server computer's reachable IPv4 address.
- The UDP messaging and TCP file-transfer examples both use port `5001`. Do not run their servers at the same time on the same host and port.
- The DNS examples use TCP port `5000`.
- The TCP file server binds to `0.0.0.0`, which listens on all network interfaces. Restrict access with a firewall and use it only on a trusted network.
- The file-transfer example does not provide authentication, encryption, integrity verification, or file-size limits. Do not use it to transfer sensitive files or expose it to an untrusted network.
- These programs are educational lab exercises, not production-ready network services.
