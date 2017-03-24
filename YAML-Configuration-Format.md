The most common way to run GradeFast is to define a YAML file that details how to grade each submission for a
particular assignment.

The GradeFast YAML configuration format consists of 4 parts:

 - grades
 - submissions
 - commands
 - config

Although this is all detailed here with references to the YAML configuration format, the only module that
actually parses YAML files is `runyaml.py`.

Within this document, "list" refers to a YAML sequence collection (or array) and "dictionary" refers to a YAML
mapping collection (or associative array).

## Grades

The `grades` part of the YAML configuration file is composed of a list of grade scores and grade sections. This
means that each item in this list represents either an actual point value for the grade, or a collection of
other grade items.

Each grade section and grade score is represented by a dictionary. For more on the format of these
dictionaries, see [[Grade Structure]].

## Commands

The `commands` part of the YAML configuration file is composed of a list of commands to run for each
submission. Each item represents either a command item (i.e. an actual command to run) or a command structure
(i.e. a list of other command items to run, possibly in a subfolder).

Each command structure and command item is represented by a dictionary. For more on the format of these
dictionaries, see [[Command Structure]].

## Config

This section of the YAML configuration file has miscellaneous configuration options. Unlike the others, it is
not a list, but rather just a dictionary. **It is _NOT_ required, and all properties are optional.**

It can have any of these properties:

 - `submission regex` _(string)_ - A regular expression used to match submission folder/file names. The first
   captured group (section in parenthesis) is used as the name of the submission. (When starting GradeFast,
   you must choose a folder (or multiple folders) that contain the submissions you want to grade; this helps
   ensure that you don't end up trying to grade `Thumbs.db` or `.DS_Store`, and allows your submissions to have
   meaningful names.)
 - `check zipfiles` _(boolean; optional)_ - Whether to check if any zipfiles in the directory also match
   `submission regex` (without the trailing `.zip`) and, if there isn't already a matching folder, extract the
   zipfiles.
 - `check file extensions` _(list; optional; default: [])_ - Whether to check if any normal files in the
   directory also match `submission regex`. This should be a list of file extensions that are appended on to
   the end of `regex` to indicate files to look for. If matching files are found, they are *moved* to a folder
   that matches the name of the file, unless such a folder already exists.
 - `save file` _(string)_ - The path to the file to save the grade data in. If the path is relative, it is
   resolved relative to the YAML configuration file. If not provided, then no save file is created. This file
   is also checked on startup to pick up where we left off (if possible). **NOTE: The contents of these save
   files are parsed and created by Python's [pickle](https://docs.python.org/3/library/pickle.html) library.
   _MALICIOUS FILES COULD RUN ARBITRARY CODE!_ Make sure that you trust a file before specifying it here.**
 - `terminal shell` _(list)_ - A command to run to open a terminal/command prompt window in a certain
   directory. (See "Commands" below for format of list.) Within the list, a list item (i.e. argument) with a
   value of `null` will be replaced with the path to open. Also, the current working directory will be set to
   the directory to open.
 - `command shell` _(list)_ - A command to run to execute the command items in the "command" section. (See
   "Commands" below for format of list.) Within the list, a list item (i.e. argument) with a value of `null`
   will be replaced with the shell command to execute.

### Commands in the Config section

In the config section, commands (for "terminal shell" and "command shell") must be specified as lists. The
first item is the program to run and the rest are arguments to the program.

These commands also specify that a value of `null` should be used to indicate where the variable arg should be.
Null can be indicated `null`, `Null`, `NULL`, or `~` in YAML.

# Example

```yaml
---
grades:
- name: Problem Solving
  points: 15

- name: Lab Attendance
  points: 5

# This is a section (grade structure) that contains other grade items
- name: Functionality
  deduct percent if late: 20

  # These deductions apply to this entire section
  hints:
  - name: "Not enough test cases"
    value: -5
  - name: "Not enough test cases"
    value: -10
  - name: "First test case failed"
    value: -5
  - name: "Second test case failed"
    value: -5

  # Grades that are part of the "Functionality" section
  grades:
  - name: "Part 1: Class Design"
    points: 20
    # These point hints are used by the gradebook to try to assist you
    hints:
    - name: "Missing constructor"
      value: -5
    - name: "Private state not properly encapsulated"
      value: -10

  - name: "Part 2"
    grades:
    # Here we have another section of grading items
    - name: "Main Method"
      points: 10
      default points: 4
      # These point hints are positive to add to the default point value
      hints:
      - name: "[0] outputs 1.0"
        value: 3
      - name: "[1] is True"
        value: 2
      - name: "[2] is False"
        value: 1
    - name: "Auxiliary Methods"
      points: 15

  - name: Code Style
    points: 35

submissions:
  # The directory full of folders for each submission.
- path: "C:\\Users\\Me\\Downloads\\Lab1 Download"
  # The regular expression to match with the folders.
  regex: "^[0-9]+-[0-9]+ - (.+) - .+$"
  # If anything matching zip folder isn't unzipped, unzip it
  check zipfiles: true
  # If any loose .java files are lying around, move them into folders
  check files: ["java"]

commands:
- name: Test Opener
  command: echo "Hey, there!"
# The `folder: "."` triggers a folder listing and allows the grader
# to choose a subfolder (if necessary) as the working directory
# (allows for varying folder structures)
- folder: "."
  environment:
    # Add an environmental variable to the environment for all these
    # sub-commands
    IN_PROJECT: my grading project
  commands:
  - name: Setup
    command: >
      cp -R "$SUPPORT_DIRECTORY/template" . &&
      mv Poly{String,Eval,Derive,Root}.java poly/stu/
  - name: Compile PolyTest
    command: "javac -Xlint PolyTest.java"
  - name: Run PolyTest
    command: "java PolyTest"
    # Compare the output against this diff file
    diff:
      file: "polytest-expected-output.txt"
      collapse whitespace: yes
  - name: View Code
    command: "vim -p poly/stu/Poly{Eval,Derive,Root}.java"
  # Run some more commands in a subfolder
  # This regex is matched against the folders in the working
  # directory and the first matching folder found is chosen
  - folder: ["^test_[A-Za-z]{3}[0-9]{4}$"]
    commands:
    - name: Run test in subdirectory
      command: >
        javac MyTest.java && java MyTest
- name: Test Closing
  command: "echo 'All done!'"

config:
  # Save file relative to the YAML file
  save file: "yaml test.data"
  # Parse commands using git bash (MinGW) rather than cmd
  command shell: ["C:\\Program Files\\Git\\bin\\bash.exe", "-c", ~]
  # Open bash terminals instead of normal windows command prompts
  terminal shell: ["C:\\Program Files\\Git\\git-bash.exe"]

```
