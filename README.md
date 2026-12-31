# Pipex

A C program that connects two commands with a pipe, like the shell does.

This command:

```bash
./pipex infile "grep a" "wc -l" outfile
```

does the same as:

```bash
< infile grep a | wc -l > outfile
```

## How to use it

```bash
make
./pipex infile "command1" "command2" outfile
```

If a command does not exist, the program prints an error and returns code 127, like the shell.

## How it works

1. The program creates a pipe.
2. A first process reads `infile` and runs the first command. Its result goes into the pipe.
3. A second process reads the pipe and runs the second command. Its result goes into `outfile`.
4. To find each command, the program searches the folders in `PATH`.

Main system functions: `pipe`, `fork`, `dup2` and `execve`.

## Files

- `pipex.c`: the pipe and the two processes
- `util.c`: helper functions
- `libft/`: my C library
