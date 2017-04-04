GradeFast uses a YAML configuration format to determine how to grade each submission for a particular assignment.

On this page, "list" refers to a YAML sequence collection (or array) and "dictionary" refers to a YAML mapping collection (or associative array).

The GradeFast YAML configuration format consists of 3 parts:

 - [`grades`](#Grades) - list
 - [`commands`](#Commands) - list
 - [`config`](#Config) - dictionary (optional)

When writing a YAML configuration file, **never use absolute file paths!** To keep your configuration file platform-agnostic, use relative file paths, and always use forward slashes (`/`), even on Windows. For more, see the [[FAQ]].

## Grades

The `grades` part of the YAML configuration file is composed of a list of grade scores and grade sections. This means that each item in this list represents either an actual point value for the grade, or a collection of other grade items.

Each grade section and grade score is represented by a dictionary. For more on the format of these dictionaries, see [[Grade Structure]].

## Commands

The `commands` part of the YAML configuration file is composed of a list of commands to run for each submission. Each item represents either a command item (i.e. an actual command to run) or a command set (i.e. a list of other command items to run, possibly in a subfolder).

Each command set and command item is represented by a dictionary. For more on the format of these dictionaries, see [[Command Structure]].

## Config

This section of the YAML configuration file has miscellaneous configuration options. Unlike the others, it is not a list, but rather just a dictionary. **It is _NOT_ required, and all properties are optional.**

<table>
<tbody>

<tr>
<td><code>submission regex</code> (<i>string</i>)</td>
<td>A regular expression used to match submission folder/file names
    <ul>
        <li>When starting GradeFast, you choose the folder(s) that contain the submissions you want
            to grade</li>
        <li>Only folder items that match this regex are used (so you don't end up grading
            "Thumbs.db" or ".DS_Store" or "index.html")</li>
        <li>If this isn't provided, then all folders and files are considered.</li>
        <li>The first capture group (section of the regex in parenthesis) is used as the name of
            the submission</li>
    </ul>
</td>
</tr>

<tr>
<td><code>check zipfiles</code> (<i>boolean</i>)</td>
<td>Whether to check if any zipfiles in the chosen folders also match <code>submission regex</code>
    <ul>
        <li>If the filename of a zipfile matches (without the trailing ".zip"), then it will be
            extracted to a new folder with the same name</li>
        <li>If a folder with that name already exists, then the zipfile will not be extracted</li>
        <li>If <code>submission regex</code> is not provided, but this is, then all zipfiles in the
            user's chosen folder are extracted and used.</li>
    </ul>
</td>
</tr>

<tr>
<td><code>check file extensions</code> (<i>list</i>)</td>
<td>Whether to check if any normal files in the chosen folders match <code>submission regex</code>
    <ul>
        <li>This property is a list of file extensions (e.g. <code>[py, java, c]</code>)</li>
        <li>Each file extension on the list is "appended" onto <code>submission regex</code> to
            find matching files</li>
        <li>For any matching files, they are moved to a folder that matches the name of the file
            (unless such a folder already exists).</li>
        <li>Please don't include <code>zip</code> as one of these file extensions if <code>check
            zipfiles</code> is on; it will only make you cry.</li>
    </ul>
</td>
</tr>

<tr>
<td><code>save file</code> (<i>string</i>)</td>
<td>The path to a file to save the grade data in, as we are processing it
    <ul>
        <li>This path is relative to the folder containing the YAML configuration file</li>
        <li>If this is not provided, then no save file is created (so, if your machine crashed
            while you're running GradeFast, you're SOL)</li>
        <li>This path is checked on startup; if a save file already exists there, GradeFast will
            use it so you can pick up grading where you left off</li>
        <li>The save file is parsed by Python's
            <a href="https://docs.python.org/3/library/pickle.html">pickle</a> library, which means
            that <i>malicious save files could execute arbitrary code!</i></li>
    </ul>
</td>
</tr>

<tr>
<td><code>log file</code> (<i>string</i>)</td>
<td>The path to a file to log all output to
    <ul>
        <li>This path is relative to the folder containing the YAML configuration file</li>
        <li>This is usually more effective than piping the gradefast command through
            <code>tee</code> since it includes user input as well</li>
        <li>If a log file already exists at this path, it is appended to (not overwritten)</li>
    </ul>
</td>
</tr>

</tbody>
</table>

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

commands:
- name: Test Opener
  command: echo "Hey, there!"

- folder: src
  environment:
    # Add an environment variable to the environment for all these sub-commands
    IN_PROJECT: my grading project
  commands:
  - name: Setup
    command: >
      cp -R "$CONFIG_DIRECTORY/template" . &&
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
  # This regex is matched against the folders in the working directory
  - folder: ["^test_[A-Za-z]{3}[0-9]{4}$"]
    commands:
    - name: Run test in subdirectory
      command: >
        javac MyTest.java && java MyTest
- name: Test Closing
  command: "echo 'All done!'"

config:
  # The regular expression to match with the folders.
  submission regex: "^[0-9]+-[0-9]+ - (.+) - .+$"
  # If anything matching zip folder isn't unzipped, unzip it
  check zipfiles: true
  # If any loose .java files are lying around, move them into folders
  check file extensions: ["java"]
  # Save file relative to the YAML file
  save file: "yaml test.data"
  # Log file relative to the YAML file
  log file: "yaml test.log"

```
