# Packet Analyzer: Deep Packet Inspection (DPI) Engine

## Overview

The Packet Analyzer is a high-performance C++ tool designed to perform Deep Packet Inspection (DPI) on network traffic. Unlike standard firewalls that only examine packet headers, this engine inspects the contents of network payloads to identify, classify, and filter traffic in real-time.

This project provides a robust framework for understanding network protocol stacks, traffic flow tracking, and application-layer inspection.

## Key Features

* **Protocol Parsing**: Decodes Ethernet, IP, and TCP headers to reconstruct network flows.
* **Flow Tracking**: Identifies and maintains the state of connections using the 5-tuple (Source IP, Destination IP, Source Port, Destination Port, and Protocol).
* **SNI Extraction**: Specifically inspects TLS/HTTPS traffic to identify the domain names requested by users.
* **Multi-threaded Architecture**: Includes a high-performance version (`dpi_mt.cpp`) capable of handling large captures efficiently.
* **Traffic Filtering**: Capable of blocking specific application traffic based on predefined rules.

## How It Works

The engine operates by processing PCAP files through a multi-layered pipeline:

1. **Ingestion**: Reads raw network packets from a PCAP source.
2. **Parsing**: Strips headers layer-by-layer to access the application payload.
3. **Flow Management**: Maps packets to specific connections using hash-map based tracking.
4. **Inspection**: Performs DPI to extract metadata such as SNI (Server Name Indication) for HTTPS connections.

## Project Structure

* `include/`: Header files defining the project architecture and data structures.
* `src/`: Core logic implementation, including both simple and multi-threaded engine versions.
* `generate_test_pcap.py`: Script used to create test traffic datasets.

## Technical Background

The engine is built on the understanding that network packets act as encapsulated layers. By identifying the 5-tuple, the system maintains a "conversation" state between devices, allowing it to apply security rules consistently across every packet in a stream.
