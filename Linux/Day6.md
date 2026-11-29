- Ctrl+C	Sends SIGINT, usually terminating the foreground process.
  Ctrl+Z	Sends SIGTSTP, suspending the foreground process.
- zombie process: the process is completely executed but its parent process has not collected itse exit state so you  cannot kill it using kill -9 too because the process has been exectued already
- State:
    R	Running or runnable: The process is executing or waiting for CPU time.
    S	Interruptible sleep: The process is waiting for an event.
    D	Uninterruptible sleep
    T	Stopped or suspended: The process has been suspended.For example, when you press Ctrl+Z.
    Z	Zombie: A zombie is a process that has already finished execution, but its parent has not yet collected its exit status.The process is no longer executing.It remains in the process table until the parent reaps it
    I	Idle kernel thread
- pgrep:Searches for processes by name. eg:pgrep sleep
- Terminating process:
    - kill 123 (send SIGTERM)
    - kill -9 123 (send SIGKILL)
    - Terminating process based on their name: eg: pkill sleep
- $! Represents the PID of the most recently started background process in the current shell.
- $? Represents the exit status of the most recently executed command.