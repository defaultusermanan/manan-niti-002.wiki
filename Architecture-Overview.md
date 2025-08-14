# Architecture Overview

The `manan-niti-002` project is a simple Node.js application with the following structure:

## File Structure

- **index.js**: The main entry point of the application. It sets up an HTTP server that responds with a plain text message.
- **README.md**: Provides a brief description of the repository.

## Application Flow

1. The `http` module is used to create an HTTP server.
2. The server listens on port 3000.
3. When a request is received, the server responds with a `200 OK` status and the message `Hello, World!`.

This minimalistic architecture is ideal for demonstrating the basics of Node.js HTTP server functionality.