# TCP Client-Server Chat Application

This project implements a simple TCP-based client-server chat application using C socket programming.

## Files
- server.c : Server-side program
- client.c : Client-side program

## How to Compile
```bash
gcc server.c -o server
gcc client.c -o client

## How to Run

### Start the server
./server 5000

### Start the client
./client 127.0.0.1 5000

## Notes
- Server must be started before the client
- Type `Bye` to terminate the chat
- Works on Linux / WSL

