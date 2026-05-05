# TCP Multi-Server File Transfer System (Java Implementation)

A robust TCP-based file transfer system designed to evaluate network performance and bottleneck behavior in varying wireless environments[cite: 7, 8, 9].

This project implements a multithreaded client–server architecture where a client retrieves a sequence of 160 files from two distinct servers using a configurable request pattern. The system is optimized for experimental measurement of total transfer time, throughput, and signal strength (RSSI) impact[cite: 7, 9].

Developed as part of the course:
**Wireless Networks and Mobile Communications**  
Athens University of Economics and Business (AUEB)

---

## Overview

The system architecture consists of:
- **Multithreaded Java Server**: Handles concurrent requests and serves content from a specified directory.
- **Sequential Java Client**: Requests 160 files (`s001.m4s` to `s160.m4s`) in configurable batches[cite: 7].
- **Performance Evaluation**: Automated timing of download cycles for different server load distributions[cite: 7, 9].

### Request Scheduling ($n_A : n_B$)
To experiment with different network loads, the client uses parameters to define a cycle[cite: 7, 9]:
- **$n_A$**: Number of consecutive files requested from **Server A**[cite: 7, 9].
- **$n_B$**: Number of consecutive files requested from **Server B**[cite: 7, 9].
The system loops through these cycles until all 160 files are successfully downloaded[cite: 7].

---

## Architecture

### Server (`Server.java`)
- **Concurrency**: Spawns a new thread for every incoming client connection[cite: 8].
- **Directory Validation**: Ensures the specified file path exists before starting the listener[cite: 8].
- **Communication**: Utilizes `ObjectOutputStream` and `ObjectInputStream` for structured data exchange[cite: 8].

### Client (`Client.java`)
- **Connection Management**: Establishes a new TCP socket for each file request to accurately measure connection overhead[cite: 7].
- **Data Integrity**: Verifies the file size received against the bytes actually transferred[cite: 7].
- **Metrics**: Outputs a final summary string specifically formatted for experimental logging[cite: 7].

---

## Project Structure

```
wireless-multipath-file-transfer/
│
├── src/
│   ├── Server.java      
│   └── Client.java      
│
├── experiments/
│   └── experimental_report.pdf
│
├── README.md
├── RUNNING.md
```

---

## Application Protocol

The client and server communicate via a custom application-layer protocol:

- **Request Phase**: The client sends the filename as a Java String object.
- **Header Phase**: The server responds with a Long (8-byte binary format) representing the file size in bytes, or -1 if the file is missing.
- **Data Phase**: The server streams the raw file bytes in 8KB chunks for efficiency.
- **Conclusion**: The client verifies the integrity by comparing the received bytes to the header size before closing the socket.

---

## Experimental Study

The accompanying report in the `experiments/` folder provides a comparative analysis of two main scenarios:

### Experiment 1: Wireless-only
Evaluates performance when both servers share a wireless medium.

### Experiment 2: Hybrid
Analyzes the shift in network bottlenecks when one server is connected via Ethernet.

### Key Insight
Performance is optimized (total time is minimized) when the request ratio $n_A:n_B$ favors the server with higher throughput and better RSSI.

---

## Key Concepts Demonstrated

- **TCP Socket Programming**: Using the `java.net` library for reliable data transfer.
- **Multithreading**: Utilizing Java Threads to handle concurrent client requests on the server side.
- **Custom Protocol Design**: Implementation of binary framing and structured object streams.
- **Network Bottleneck Analysis**: Evaluating how physical layer conditions (RSSI) and link types (WiFi/Ethernet) affect application-layer performance.

---

## Technologies Used

- **Java 8+**: Core language for server and client implementation.
- **TCP Sockets**: Reliable transport layer communication.
- **iperf3**: External tool used for baseline throughput benchmarking.
- **Pandas/Matplotlib**: (Optional) Used for generating the experimental plots found in the report.

---

## Authors

- **Anastasios Nektarios Loukas**
- **Konstantina Karapetsa**