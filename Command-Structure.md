A "Command" in GradeFast represents a command or program to run on a user's submission. Within the source code and documentation, there are 2 types of command objects:

**command structure**: A list of command items and/or other command structures

**command item**: An actual command

### Command Items

A command item is a dictionary with the following elements:

 - `name` _(string; required)_ - An identifier for the command
 - `command` _(string; required)_ - The actual command to run (run through a
   preconfigured shell (`config["command shell"]` in the YAML file) or the
   system's default shell)
 - `environment` _(dictionary; optional)_ - Environmental variables for this
   command
 - `background` _(boolean; optional)_ - Whether to run this command in the
   background (only used if both `input` and `diff` are not set).
 - `input` _(string; optional)_ - Some input to use for stdin for the command.
   _**NOTE:** If `input` is set, you will not be able to provide program input
   through the terminal!_ One alternative is to use input redirection in
   `command` (depending on your shell).
 - `diff` _(dictionary or string; optional)_ - Something to compare the output
   of the command to. If a string is provided, it is used as the `file`
   property in the dictionary. _**NOTE:** If `diff` is set, then all output for
   the command is buffered until the command terminates! If the command
   requires input from the user, you will not be able to enter it yourself._
   (See `input` above for alternatives.)

If `diff` is provided and is a dictionary, it should have the following
properties. _Either `file` or `command` must be provided - **NOT BOTH!**_

 - `file` _(string)_ - A file to compare the output of the command to (either
   an absolute path or a path relative to the YAML file).
 - `command` _(string)_ - A command to run whose output is compared with the
   output of the "real" `command`. Like the "real" `command` (above), this is
   run through either the "command shell" specified in the YAML file or the
   system's default shell.
 - `collapse whitespace` _(boolean; optional)_ - Whether to replace repeated
   whitespace characters in lines with a single space before doing a diff.
   May cause information loss if the whitespace in the output is important.

### Command Structure

A command structure is a dictionary with the following elements:

 - `folder` _(string or list; required)_ - Either a string representing a
   path to a relative subfolder, or a list of regular expressions
   representing possible subfolders. This becomes the new working
   directory for all sub-commands.
 - `environment` _(dictionary; optional)_ - Environmental variables for
   these commands
 - `commands` _(list; required)_ - Commands to run in the subfolder

When a command structure is encountered, the user running GradeFast is
prompted with a list of the files in the folder and are asked whether they
are pleased or whether they want to enter the path to a different folder.
This allows some flexibility in the folder layout for submissions.

Many times, a command structure is created with `folder` equal to `"."`.
This allows the user to see the files inside and possibly choose a different
location for the folder.

By default (i.e. for top-level commands), the working directory is the folder at
the root of the submission it's running in.

Also, each command's environment contains the following environmental variables:

 - `SUBMISSION_DIRECTORY` - The path to the root directory for the current
   submission.
 - `CURRENT_DIRECTORY` - The path to the subfolder of the submission's root
   directory that we are working out of.
 - `SUBMISSION_NAME` - The name of the current submission.
 - `SUPPORT_DIRECTORY` (or `HELPER_DIRECTORY`) - The path to the location of the
   YAML file (if started through `runyaml.py`)

### Example

For an example, see the [[YAML Format wiki page|YAML-Format]] ("commands" section of the YAML file).
