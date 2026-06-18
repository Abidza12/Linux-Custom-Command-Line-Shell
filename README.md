# Linux-Custom-Command-Line-Shell
The Custom Command Line Shell project is a simplified UNIX-like shell developed in the C
programming language to replicate fundamental shell operations and demonstrate practical
concepts of Operating Systems, especially process creation, command execution,
synchronization, and signal handling.

The shell accepts user input, parses commands into executable arguments, creates child processes using
fork(), executes commands through execvp(), and synchronizes parent-child execution using
waitpid(). The shell supports both absolute and relative path execution, enabling users to run commands
like /bin/ls or ls. Additional enhancements include built-in commands (cd, pwd, exit),
command history, background execution using &, signal handling for Ctrl+C, and
environment variable expansion using $VARIABLE.

Features

Read and Parse User Input

The shell continuously prompts the user using myShell> and reads commands via fgets(). Input is
tokenized using strtok() to separate commands and arguments.
Execute Commands using fork() and execvp()
The shell creates a child process for each external command.
● fork() creates a duplicate process
● execvp() replaces the child process image with the requested command
Parent Process Waits using waitpid()
The parent shell waits for foreground processes to complete before accepting the next command.
Handle Invalid Commands Gracefully
If a command is not recognized, execvp() fails and an appropriate error message is displayed using
perror().
Support Absolute and Relative Paths
Users can execute commands from:
● Absolute paths: /bin/ls
● Relative paths: ./program

Additional Features Implemented
Built-in Commands
● cd → Change directory
● pwd → Display current working directory
● exit → Terminate shell
● history → Display previously entered commands
Command History

Custom Command Line Shell
Stores up to 100 commands using a 2D character array.
Background Execution
Commands ending with & execute in the background without blocking the shell.
Signal Handling (Ctrl+C)
Intercepts SIGINT and prevents shell termination, reminding users to type exit.
Environment Variable Expansion
Supports variables like $HOME or $PATH.

Technology Used

Programming Language
● C Language
Libraries Used
● stdio.h → Input/output functions
● stdlib.h → General utilities
● string.h → String manipulation
● unistd.h → UNIX system calls
● sys/wait.h → Process synchronization

● signal.h → Signal handling
System Calls and Core Functions
● fork()
● execvp()
● waitpid()
● getcwd()
● chdir()
● signal()
● getenv()

Code Snippets

Signal Handling
void handle_sigint(int sig) {
printf("\nUse 'exit' to quit the shell.\n");
printf("myShell> ");
fflush(stdout);
}
This function prevents abrupt shell closure when Ctrl+C is pressed.

Command Parsing
void parse_input(char input[], char *args[], int *background) {
int i = 0;
char *token;

*background = 0;
token = strtok(input, " ");

while (token != NULL) {
if (token[0] == '$') {

Custom Command Line Shell
char *env = getenv(token + 1);
if (env != NULL) {
args[i++] = env;
}
} else {
args[i++] = token;
}

token = strtok(NULL, " ");
}

args[i] = NULL;

if (i > 0 && strcmp(args[i - 1], "&") == 0) {
*background = 1;
args[i - 1] = NULL;
}
}
This section tokenizes input, expands environment variables, and checks for background execution.

Process Execution
pid_t pid = fork();
if (pid == 0) {
execvp(args[0], args);
}
else {
waitpid(pid, NULL, 0);
}
