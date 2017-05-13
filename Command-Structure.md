<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

A "Command" in GradeFast represents a command or program to run on a user's submission. Within the
source code and documentation, there are 2 types of command objects:

**command set**: A list of command items and other command sets

**command item**: An actual command

These objects are used in the [[YAML Configuration Format]], and are also used in the GradeFast
source code (see [models.py](https://github.com/jhartz/gradefast/blob/master/gradefast/models.py)).

### Command Items

A command item has the following properties:

- `name` _(string; required)_ - An identifier for the command
- `command` _(string; required)_ - The actual command to run. By default, this is parsed by the
  operating system's default shell (`cmd` on Windows; `bash`, `sh`, etc. on other platforms), but
  the shell can be overridden with a command-line argument when running GradeFast ("--shell").
- `environment` _(dictionary; optional)_ - Environment variables for this command. This is used in
  addition to any environment variables defined in parent command structures.
- `background` _(boolean; optional)_ - Whether to run this command in the background
- `passthrough` _(boolean; optional)_ - Don't wrap the process's I/O pipes (stdin, stdout, stderr);
  rather, let it inherit GradeFast's I/O descriptors. This means that GradeFast cannot provide
  input to the process (`input`), GradeFast cannot check the output (`diff`), and all I/O with the
  process will not be recorded in any logs. This is required when running a program like `vim` that
  wants more control of the terminal. It is also useful when dealing with a command that produces
  an excessively large amount of output (GradeFast's I/O wrapping can be slow in this case).
- `input` or `stdin` _(string; optional)_ - Some input to use for stdin for the command. Pro-tip:
  Many times, it is easier to use shell redirection in `command` instead of providing input here.
  This cannot be provided if `passthrough` is true.
- `diff` _(dictionary or string; optional)_ - Something to compare the output of the command to.
  If a string is provided, it is used as the `file` property in the dictionary (see below). This
  property is ignored for background commands.  This cannot be provided if `passthrough` is true.

If `diff` is provided and is a dictionary, it should have the following properties.
*One and only one* of `content`, `file`, `submission_file`, or `command` must be provided.

- `content` _(string)_ - Content to compare the output of the command to.
- `file` _(string)_ - A file to compare the output of the command to (relative to the YAML
  configuration file).
- `submission file` _(string)_ - A file to compare the output of the command to (relative to the
  current directory that we are running the command in).
- `command` _(string)_ - A command to run whose output is compared with the output of the "real"
  `command`. Like the "real" `command` (above), this is run through either the operating system's
  default shell, or the shell specified on the command line with the "--shell" argument.

- `collapse whitespace` _(boolean; optional)_ - Whether to replace repeated whitespace characters
  in lines with a single space before doing a diff. May cause information loss if the whitespace
  in the output is important.

### Command Sets

A command set has the following properties:

- `name` _(string; optional)_ - A title for this group of commands.
- `folder` _(string or list; optional)_ - Either a string representing a path to a relative
  subfolder, or a list of regular expressions representing a path of subfolders. This becomes the
  new working directory for all sub-commands.
- `confirm folder` _(boolean; optional)_ - Whether to confirm the contents of the folder before
  continuing (and allow the user to choose a different one if necessary). Defaults to   true   if a
  `folder` is provided, or `false` otherwise.
- `environment` _(dictionary; optional)_ - Environmental variables for the sub-commands
- `commands` _(list; required)_ - Commands to run in the subfolder (as a list of command items or
  more command sets)

To support more flexible folder layouts, when GradeFast is running commands, every time it runs
into a new command set (including the topmost root command set), it will prompt you to make sure
that the folder it found is acceptable.

By default (i.e. for commands in the top-level command set), the working directory is the folder at
the root of the submission it's running in.

Also, each command's environment contains the following environmental variables:

- `SUBMISSION_NAME` - The name of the current submission.
- `CONFIG_DIRECTORY` - The path to the folder that contains the YAML configuration file. (For
  historical reasons, this is also available as `HELPER_DIRECTORY` and `SUPPORT_DIRECTORY`.)

### Example

For an example, see the [[YAML Configuration Format wiki page|YAML-Configuration-Format]]
("commands" section of the YAML configuration).

