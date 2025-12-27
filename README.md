# Minigrep

This is a command-line tool built following the I/O project chapter in **"The Rust Programming Language"** book.

This project serves as a summary of various skills learned so far and an exploration of more standard library features. It is a command-line tool that interacts with file and command-line input/output to practice Rust concepts.

## Overview

Rust's speed, safety, single binary output, and cross-platform support make it an ideal language for creating command-line programs. This project implements a simplified version of the classic command-line search tool: **grep** (Globally search a Regular Expression and Print).

The simplest usage scenario for grep is searching for a specified string in a specific file. To do this, `minigrep` takes a file path and a string as arguments, reads the file, finds lines containing the string argument, and prints those lines.

## Features

*   **Search**: Accepts a query string and a file path to search within.
*   **Environment Variables**: Reads environment variables to allow users to configure the tool's behavior (e.g., setting `IGNORE_CASE=1` for case-insensitive search).
*   **Standard Error**: Prints to standard error (`stderr`) instead of standard output (`stdout`) for error messages. This allows users to redirect successful output to a file while still seeing error messages on the screen.

## Usage

To run the program, use `cargo run` followed by the search string and the filename:

```bash
cargo run -- <query> <filename>
```

Example:

```bash
cargo run -- to poem.txt
```
