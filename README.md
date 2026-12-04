# Network Security & Scanning Tools

A collection of Python security scripts designed for basic client-server communication and network reconnaissance.

## Project Structure

*   `FinalServer.py`: A robust multi-threaded server script that initializes socket binding, listens for incoming TCP traffic, and handles data stream life cycles cleanly.
*   `FinalClient.py`: A client script configured to establish standard network socket connections, transmit commands, and process server-echoed responses.
*   `FinalPortScanner.py`: A high-performance, multi-threaded TCP port scanner built to concurrently resolve target hosts and evaluate open service ports efficiently.

## Prerequisites

Ensure you have Python 3 installed on your environment before running these utilities:

```bash
python3 --version
```

## Setup & Execution

### 1. Running the Socket Communication System

First, start the server application so it can bind to the designated port and begin listening for connections:

```bash
python3 FinalServer.py
```

Next, open a secondary terminal pane and execute the client application to connect and exchange data payloads:

```bash
python3 FinalClient.py
```

### 2. Utilizing the Port Scanner

To execute network reconnaissance against a specific target infrastructure or host address, run the port scanner interface:

```bash
python3 FinalPortScanner.py
```

## Features & Implementation Highlights

*   **Socket Multi-Threading:** Handles concurrent execution safely to maximize performance throughput.
*   **Error Handling:** Features proactive exception handling for graceful shutdowns, terminal disconnects, or unreachable host errors.
*   **Best Practices:** Built purely with Python standard libraries (`socket`, `sys`, `concurrent.futures`, `datetime`).

