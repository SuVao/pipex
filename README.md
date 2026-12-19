# pipex

A C implementation of a two-command pipeline, reproducing the core behaviour of a shell pipeline with input and output redirection.

## Usage

```bash
./pipex infile "command 1" "command 2" outfile
```

The program is intended to reproduce the equivalent of:

```bash
< infile command1 | command2 > outfile
```

For example:

```bash
./pipex infile "grep hello" "wc -l" outfile
```

## Implementation

The program uses Unix process and file-descriptor primitives:

- `pipe()` to create the inter-process communication channel.
- `fork()` to create the child processes.
- `open()` to access the input and output files.
- `dup2()` to redirect standard input and output.
- `execve()` to execute the requested commands.
- `waitpid()` to wait for child-process completion.

Command lookup and supporting string operations are implemented in the utility files and bundled Libft directory.

## Build

Requirements: a Unix-like environment, a C compiler, and GNU Make.

```bash
make
```

## Make targets

```bash
make clean
make fclean
make re
```

## Project structure

- `pipex.c`: process creation, pipe setup, redirection, and program entry point.
- `utils.c`, `utils2.c`: command lookup and supporting operations.
- `pipex.h`: declarations and system headers.
- `Libft/`: bundled C utility library.

## Concepts

Processes, file descriptors, pipes, redirection, environment variables, command execution, error handling, and process synchronisation.
