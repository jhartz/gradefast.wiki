The Grader itself ([gradefast/grader/**grader.py**]) controls the grading process, but it outsources to 2 other modules to interact with the user and the operating system:

- [gradefast/grader/**graderio.py**] handles interaction with the user.
  - `GraderIO` class: an abstract class with several concrete implementations, allowing for multiple ways that a user can interact with GradeFast
  - `CLIGraderIO` and `ColorCLIGraderIO` classes: concrete implementations of GraderIO that interact with the user through a terminal window (good ol' stdin/stdout)

- [gradefast/grader/**graderos.py**] handles interaction with the operating system.
  - `GraderOS` class: an abstract class with several concrete implementations, allowing the user to interact with files and run commands on the same machine that GradeFast is running on, or possibly a remote machine (not implemented yet)
  - `LocalOS` class: a concrete implementation of `GraderOS` for running commands on and interacting with the local machine that GradeFast is running on
    - `LocalWindowsOS`, `LocalMacOS`, `LocalLinuxOS` classes: extensions of `LocalOS` that implement operating-system-specific functionality

[gradefast/grader/**grader.py**]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/grader.py
[gradefast/grader/**graderio.py**]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/graderio.py
[gradefast/grader/**graderos.py**]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/graderos.py