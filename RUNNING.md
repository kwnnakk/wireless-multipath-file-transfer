# Running Guide – TCP Multi-Server File Transfer (Java)

This document explains how to compile and run the Java-based server, client, and experiments for the Wireless Networks course.

---

## Prerequisites

- **Java Development Kit (JDK)** 8 or higher.
- **iperf3** (optional, for manual throughput verification)[cite: 9, 10].

---

## 1. Compilation

First, compile the Java source files from the `src/` directory:

```bash

javac src/Server.java 
javac src/Client.java
```

---

## 1. Start the Servers
You must start one server on each machine (or two terminals on the same machine for local testing).

### Server A

```bash

java -cp src Server <port> <file_directory_path>
```

### Server Β

```bash

java -cp src Server <port> <file_directory_path>
```

## Examples

### Linux / macOS

```bash
# Server A on port 5000, serving files from /home/user/files
java -cp src Server 5000 /home/user/files

# Server B on port 5001, serving files from /home/user/files2
java -cp src Server 5001 /home/user/files2
```

### Windows

```bash
# Server A on port 5000, serving files from C:\files
java -cp src Server 5000 C:\files

# Server B on port 5001, serving files from C:\files2
java -cp src Server 5001 C:\files2
```

## 📌 Important Notes

    - ✅ The server validates the directory path at startup. If the path is invalid, it will prompt you to enter a correct one.
    - ✅ Both servers can run on the same port number (e.g., 5000) if they are on different machines.
    - ✅ Make sure the files (`s001.m4s` to `s160.m4s`) exist in the specified directory.


---

## 2. Run the Client

From the project root directory:

```bash
java -cp src Client <nA> <nB> <IP_A> <IP_B>
```

## Parameters

| Parameter | Description                                         | Example         |
|-----------|-----------------------------------------------------|-----------------|
| `nA`      | Number of consecutive files requested from Server A | `3`             |
| `nB`      | Number of consecutive files requested from Server B | `1`             |
| `IP_A`    | IP address of Server A                              | `192.168.1.10`  |
| `IP_B`    | IP address of Server B                              | `192.168.1.20`  |

> **Important:** Both servers MUST listen on port `5000` (hardcoded in `Client.java`).

## The client will:

- Download 160 files (`s001.m4s` to `s160.m4s`)
- Measure total transfer time
- Print results to console
- Save downloaded files to `downloads/` folder

Example:
```bash
java -cp src Client 3 1 192.168.1.10 192.168.1.20
```

## Test Combinations Table

| Number of files from Server A (nA) | Number of files from Server B (nB) |
|-----------------------------------|-----------------------------------|
| 1                                 | 5                                 |
| 1                                 | 4                                 |
| 2                                 | 3                                 |
| 3                                 | 2                                 |
| 4                                 | 1                                 |
| 5                                 | 1                                 |


## Expected Client Output

```text
============================================================
CLIENT STARTED
Parameters: nA=1, nB=5
Server A: 192.168.1.10:5000
Server B: 192.168.1.20:5000
Total files to download: 160
============================================================

--- CYCLE 1 ---
[A] s001.m4s -> OK (245760 bytes)
[B] s002.m4s -> OK (245760 bytes)
[B] s003.m4s -> OK (245760 bytes)
[B] s004.m4s -> OK (245760 bytes)
[B] s005.m4s -> OK (245760 bytes)
[B] s006.m4s -> OK (245760 bytes)

============================================================
DOWNLOAD COMPLETE!
TOTAL TIME: 47.328 seconds
============================================================

RESULT FOR LOG: 1 5 47.328s
```

---

## 4. Output Files

The client automatically creates the following:

| File/Directory     | Description                                    |
|--------------------|------------------------------------------------|
| 📁 `downloads/`    | Folder containing all downloaded files        |
| 🖥️ Console output  | Total time and result log line                |

---

## Custom Protocol Summary

The client and server communicate via a custom application-layer protocol:

| Phase          | Direction          | Data              | Description                                                                             |
|----------------|--------------------|-------------------|-----------------------------------------------------------------------------------------|
| **Request**    | Client → Server    | String            | Client sends the filename as a Java String object                                       |
| **Header**     | Server → Client    | Long (8 bytes)    | File size in bytes, or -1 if missing                                                    |
| **Data**       | Server → Client    | byte[]            | Raw file bytes streamed in 8KB chunks                                                   |
| **Conclusion** | Client             |  -                | Verifies integrity by comparing received bytes to header size before closing the socket |
---

## 6. Running Experiments

To run a complete set of experiments for different (nA, nB) combinations:

```bash
# Example sequence
java -cp src Client 1 5 192.168.1.10 192.168.1.20
java -cp src Client 1 4 192.168.1.10 192.168.1.20
java -cp src Client 2 3 192.168.1.10 192.168.1.20
java -cp src Client 3 2 192.168.1.10 192.168.1.20
java -cp src Client 4 1 192.168.1.10 192.168.1.20
java -cp src Client 5 1 192.168.1.10 192.168.1.20
```

---

## Notes

    - A new TCP connection is created for each file request (connection overhead is measured)
    - The server is **multithreaded** – each client gets its own thread
    - Default port is **5000** (hardcoded in `Client.java`)
    - Timeout is set to **30 seconds per file**
    - Each file is approximately **240 KB**
    - Total data transferred: **~38.4 MB** (160 files)
---

## Troubleshooting

| Problem                           | Solution                                                                 |
|-----------------------------------|--------------------------------------------------------------------------|
| Connection refused                | Ensure server is running and IP/port are correct                         |
| File not found                    | Verify files exist on the server's directory                             |
| Address already in use            | Port is occupied – choose a different port or kill the existing process  |
| ClassNotFoundException            | Recompile with `javac src/*.java`                                        |
| Server shows "path not found"     | Enter the correct absolute path when prompted                            |
| Timeout errors                    | Check network connectivity and firewall settings                         |

### Verify network connectivity:

```bash
ping <server_ip>
```