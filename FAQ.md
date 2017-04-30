<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

### What terminal emulator should I use on Windows?

I've had pretty good luck with PowerShell; it seems to be able to handle the output coloring
properly (unlike `cmd`, where I usually have to use GradeFast's `--no-color` command line option
just to make the output readable). PowerShell also handles signals (e.g. Ctrl+C) properly, unlike
MinGW (see below).

If have Git Bash installed, and you want to use it to interpret the commands from the YAMl file
(instead of using `cmd` to interpret commands), you can use the provided file `git-bash.bat` as the
argument for GradeFast's `--shell` command line option.

### Can I safely interrupt a submission or a command (using Ctrl+C) while it is running?

tl,dr: Yes, feel free to jam out to the Ctrl+C keys when you feel the need, but be careful if
you're on Windows.

While running GradeFast, pressing Ctrl+C does not kill GradeFast; instead, it just cancels the
current task, and returns you to the next prompt. For example, if a command is currently running,
Ctrl+C will cancel the command. If a command is not running, Ctrl+C will skip the rest of the
commands in a submission, etc. It takes many presses of Ctrl+C to actually kill GradeFast.

**WARNING: If you're using MinGW on Windows** (or "Git Bash", which is based on MinGW), *do not use
Ctrl+C* while running GradeFast! Because of how MinGW is implemented, this will *immediately* kill
the GradeFast process. (If you need to cancel a currently-running command, you're better off firing
up Process Explorer and killing the command's process from there.) If you're using `cmd` or
PowerShell, you should be fine using Ctrl+C.

Also, regardless of platform, if you are at one of the "A GradeBook client is trying to connect"
prompts, avoid using Ctrl+C, due to issues that crop up when threading, I/O, and signals try to
play together.

### How does GradeFast handle path separators?

To make GradeFast YAML configuration files more platform-agnostic, whenever specifying a file path,
GradeFast prefers **forward slashes** (`/`) over backslashes (`\`), *even on Windows.*

There is rarely a reason to specify an absolute path in the YAML configuration file, which means
that this approach actually works well in helping to create a single YAML file that will work
across multiple platforms. GradeFast will automatically convert the paths to what is expected by
the underlying operating system when necessary.

NOTE: This applies to paths that are the direct value of a property in the YAML configuration file
(e.g. for the `submission file` property that is part of the `diff` property of a command).
This does *not* apply to paths that are inside of actual commands, since the commands are parsed
by the platform shell (or the `--shell` argument passed to GradeFast).

From a developer's point of view, the [[Grader]] is platform-agnostic. The actual conversion (when
calling OS-level functions) is done by the appropriate Host instance.
