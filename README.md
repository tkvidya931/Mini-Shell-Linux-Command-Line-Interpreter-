# Mini-Shell-Linux-Command-Line-Interpreter-
A Linux command-line interpreter developed in C that supports built-in commands, command pipelines, job control, and signal handling using POSIX system calls.


## Features

- Execute external Linux commands
- Built-in shell commands
- Command parsing and tokenization
- Pipeline (`|`) support
- Job control commands (`jobs`, `fg`, `bg`)
- Signal handling (`Ctrl+C`, `Ctrl+Z`)
- Custom shell prompt
- Process creation using `fork()`
- Command execution using `execvp()`

---

## Built-in Commands

The shell supports the following built-in commands:

- echo
- printf
- read
- cd
- pwd
- pushd
- popd
- dirs
- let
- eval
- set
- unset
- export
- declare
- typeset
- readonly
- getopts
- source
- jobs
- bg
- fg
- exit

---

## Technologies Used

- C Programming
- Linux System Programming
- POSIX System Calls
- GCC
- Makefiles

---

## System Calls Used

- fork()
- execvp()
- wait()
- waitpid()
- pipe()
- dup2()
- signal()
- chdir()

---

## Project Structure

```
MiniShell/
│
├── builtin_commands.c
├── scan_input.c
├── shell.h
├── main.c
├── external_cmds.txt
├── description.txt
└── README.md
```

---

## Working

1. Displays the shell prompt.
2. Reads the user command.
3. Parses the command.
4. Checks whether it is a built-in command.
5. Executes built-in commands directly.
6. Executes external commands using `fork()` and `execvp()`.
7. Executes piped commands using `pipe()`.
8. Handles signals for process control.

---

## Sample Commands

```bash
minishell$: pwd

minishell$: ls

minishell$: cd Documents

minishell$: ls | grep ".c"

minishell$: jobs

minishell$: fg
```

---

## Challenges Faced

- Parsing user input correctly.
- Implementing multiple built-in commands.
- Managing child processes.
- Implementing command pipelines.
- Handling signals (`Ctrl+C` and `Ctrl+Z`).
- Designing the shell using modular functions.

---

## Learning Outcomes

- Linux shell programming
- Process creation and management
- POSIX system calls
- Pipe implementation
- Signal handling
- Command parsing
- Modular C programming

---

## Future Enhancements

- Background process execution (`&`)
- Input and output redirection (`<`, `>`, `>>`)
- Command history
- Auto-completion
- Alias support
- Wildcard expansion

---

## How to Compile

```bash
gcc *.c -o minishell
```

---

## Run

./minishell


## Author

**Vidya T K**
