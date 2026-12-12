![Linux terminal and Bash shell](https://cdn.hashnode.com/uploads/covers/65b362cf156cee2f56004293/b9315452-d4f7-4b38-9652-b5e5a0f325e8.png)

# You Use a Linux Terminal, But Do You Know What a Shell Does?

When working with Linux, one of the first things you learn is how to open a terminal and execute commands. Commands such as `ls`, `pwd`, `mkdir`, and `cd` quickly become part of your daily routine.

But have you ever stopped to consider what actually happens when you type a command?

There are two components involved in this process: the terminal and the shell. Although they work closely together, they perform different functions. Understanding that difference makes it easier to understand how Linux handles command-line operations.

## What Exactly Is a Terminal?

A terminal provides a text-based interface through which you communicate with your computer. It allows you to enter commands and view the output returned by the system.

Rather than interacting with graphical elements such as icons, menus, and windows, you use text to perform tasks.

On a Linux desktop, you might use GNOME Terminal or Konsole. These are examples of terminal emulators: applications that provide a terminal interface within a graphical environment.

Other examples include:

- GNOME Terminal
- Konsole
- Xterm

Linux also provides virtual consoles (TTYs), which allow you to access a text-based login session without using a graphical desktop.

## What Does a Shell Actually Do?

A shell is a command interpreter. It receives commands, interprets their syntax, and coordinates their execution.

When you type a command such as:

```bash
pwd
```

The shell interprets the command and executes the appropriate program, which displays your current working directory.

The shell also provides features such as:

- Command history.
- Variables and environment configuration.
- Input and output redirection.
- Pipes for connecting commands.
- Conditional statements and loops.
- Shell scripting for automation.

Some commonly used Linux shells include:

- **Bash (Bourne Again Shell):** One of the most widely used shells on Linux distributions.
- **Zsh (Z Shell):** Popular for its customization options and interactive features.
- **Fish (Friendly Interactive Shell):** Designed with user-friendly features and convenient command-line suggestions.
- **Dash:** A lightweight POSIX-compatible shell commonly used for system scripts.

Although these shells serve similar purposes, they differ in syntax, features, and compatibility.

## How Are the Terminal and Shell Different?

The distinction becomes clearer when you look at what each component is responsible for.

| Terminal | Shell |
|---|---|
| Provides the text-based interface. | Interprets commands. |
| Accepts keyboard input and displays output. | Processes command syntax and coordinates execution. |
| Can launch different shells. | Can run with or without an interactive terminal. |
| Examples: GNOME Terminal, Konsole, Xterm. | Examples: Bash, Zsh, Fish, Dash. |

One way to think about it is to compare the terminal to a telephone and the shell to the person receiving your call.

The telephone provides the means of communication, but the person on the other end understands your request and responds to it.

The terminal provides the interface, while the shell interprets your commands.

## What Happens When You Execute a Linux Command?

Let's look at a practical example.

Suppose you open GNOME Terminal on an Ubuntu machine. The terminal starts a shell, such as Bash, and presents a command prompt.

You type:

```bash
whoami
```

The following happens:

1. You enter `whoami` using the terminal.
2. The terminal passes your input to the shell.
3. The shell interprets the command and locates the appropriate executable.
4. The command runs and returns your username.
5. The terminal displays the result.

This same interaction happens when you execute commands such as `ls`, `mkdir`, and `date`.

There is one important detail worth mentioning: the shell does not necessarily perform every operation itself. Many familiar Linux commands, including `ls` and `whoami`, are separate executable programs that the shell locates and runs. Other commands, such as `cd`, are built into the shell.

## Can a Shell Work Without a Terminal?

Yes. This is another reason the two should not be treated as the same thing.

A shell can operate without an interactive terminal.

For example, consider a scheduled task running through cron. A shell can execute a script in the background without opening a terminal window or waiting for someone to type commands.

You can also execute shell commands remotely through SSH or run scripts as part of an automated deployment process.

Similarly, a terminal emulator can be configured to launch different shells. Using GNOME Terminal does not mean you must use Bash. You can configure it to start Zsh or another supported shell instead.

## Bringing It Together

The terminal and shell are closely related, but they are not interchangeable terms.

The terminal provides the environment where you enter commands and see their output. The shell takes those commands, interprets them, and coordinates their execution.

This distinction becomes particularly useful when working with Linux servers, writing shell scripts, troubleshooting command-line issues, or automating infrastructure tasks.

The next time you open a Linux terminal, remember that the window you are interacting with and the program interpreting your commands are two different things working together.

---

**Originally published on Hashnode:** [You Use a Linux Terminal, But Do You Know What a Shell Does?](https://cloud-centric.hashnode.dev/you-use-a-linux-terminal-but-do-you-know-what-a-shell-does)

**Tags:** `linux` `bash` `terminal` `shell` `devops`
