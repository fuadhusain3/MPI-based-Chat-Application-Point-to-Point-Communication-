# MPI-Based Chat Application (Point-to-Point Communication)

A distributed chat application developed in C++ using the Message Passing Interface (MPI) to demonstrate point-to-point communication between multiple processes. The project enables message exchange among participating nodes in a parallel computing environment while showcasing fundamental concepts of distributed systems and inter-process communication.

## Overview

This project was designed to explore parallel and distributed computing concepts through the implementation of a chat application using MPI. The system allows multiple processes to communicate by sending and receiving messages directly through MPI point-to-point communication primitives.

The application demonstrates how distributed processes can interact efficiently while maintaining synchronized communication across a networked environment.

## Features

### Communication System
- Point-to-point message passing
- Real-time message exchange between processes
- Direct sender-to-receiver communication
- Support for multiple participating processes

### MPI Implementation
- Process creation and management
- Message transmission using MPI primitives
- Distributed execution across nodes
- Efficient inter-process communication

### Parallel Computing Concepts
- Process synchronization
- Distributed communication model
- Message routing and handling
- Parallel program execution

## How to Compile

```bash
mpic++ chat.cpp -o chat
```

## How to Run

Run the application with the desired number of processes:

```bash
mpirun -np 4 ./chat
```

Example with 2 processes:

```bash
mpirun -np 2 ./chat
```

## Learning Outcomes

This project demonstrates:

- Message Passing Interface (MPI)
- Point-to-Point Communication
- Distributed Systems Concepts
- Private messaging between users
- Parallel Programming
- Process Synchronization
- Inter-Process Communication (IPC)
- Message logging and history
- Network-Based Communication Models
- High Performance Computing Fundamentals

## Future Enhancements

- Group chat functionality
- Broadcast communication
- User authentication
- Graphical User Interface (GUI)
- File sharing support
- Fault tolerance and recovery mechanisms
