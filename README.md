# Operating Systems Final Project – Graph Algorithms Server

Final project for the Operating Systems course in Computer Science.

This project implements a graph-based system in C++ that combines graph algorithms, design patterns, client-server communication, multithreading, synchronization, and performance/debugging analysis tools such as Valgrind, gprof, and code coverage.

## Project Overview

The project focuses on building a modular graph algorithms server.
It starts with a basic graph data structure and an implementation of an Euler Circuit algorithm, and gradually extends into a multi-threaded client-server system that supports multiple graph algorithms.

The system demonstrates several key concepts from Operating Systems and software design:

* Graph data structure implementation
* Euler Circuit detection and construction
* Random graph generation using command-line arguments
* Client-server architecture
* Strategy and Factory design patterns
* Multithreading
* Leader-Follower thread pool model
* Pipeline architecture using Active Objects
* Valgrind memory and thread analysis
* Code coverage and profiling

## Main Features

### Graph Infrastructure

The project includes a custom graph data structure that supports graph creation, manipulation, and traversal.

### Euler Circuit Algorithm

The system implements an algorithm for finding an Euler Circuit in a graph, or proving that such a circuit does not exist.

### Random Graph Generation

The program can generate random graphs using command-line arguments such as:

* Number of vertices
* Number of edges
* Random seed

### Multiple Graph Algorithms

In addition to Euler Circuit, the project supports several additional graph algorithms using a flexible architecture based on the Strategy and Factory design patterns.

### Client-Server Architecture

A server receives graph-related requests from clients and returns the requested algorithm results.

### Multithreading

The server supports concurrent request handling using multiple threads.

### Leader-Follower Model

One version of the server is implemented using the Leader-Follower thread pool pattern, allowing efficient handling of multiple client requests.

### Pipeline with Active Objects

Another version of the server uses a pipeline architecture with Active Objects, where each stage is responsible for part of the processing flow.

### Analysis Tools

The project includes analysis using:

* Valgrind Memcheck
* Valgrind Helgrind
* Valgrind Callgrind
* gprof
* Code coverage reports

## Technologies Used

* C++
* Makefile
* Linux / Unix system calls
* Sockets
* Threads
* Valgrind
* gprof
* gcov / code coverage tools

## Project Structure

```text
.
├── include/
│   ├── algo/
│   └── graph/
├── src/
│   ├── algo/
│   └── graph/
├── part1/
├── part2/
├── part3/
├── part4/
├── part6/
├── part7/
├── part8/
├── part9/
├── part10_11/
└── tests/
```

## Build Instructions

To compile a specific part of the project, enter the relevant directory and run:

```bash
make
```

Example:

```bash
cd part7
make
```

## Running the Project

The execution command may differ between parts.
For example, a random graph program may receive parameters such as:

```bash
./main -v 6 -e 8 -s 42
```

Where:

* `-v` represents the number of vertices
* `-e` represents the number of edges
* `-s` represents the random seed

For client-server parts, run the server first and then run the client from a separate terminal.

## Testing

The project includes tests using Doctest.

To run tests, enter the relevant test/build directory and run:

```bash
make test
```

or compile and run the test executable manually, depending on the specific part.

## Memory and Thread Analysis

Valgrind was used to detect memory leaks, invalid memory accesses, and threading issues.

Example Memcheck command:

```bash
valgrind --leak-check=full --track-origins=yes ./program
```

Example Helgrind command:

```bash
valgrind --tool=helgrind ./program
```

Example Callgrind command:

```bash
valgrind --tool=callgrind ./program
```

## Code Coverage

Code coverage reports were generated to verify that the implemented code was tested.

Typical commands include:

```bash
gcov file.cpp
```

or coverage generation through the Makefile, depending on the specific part.

