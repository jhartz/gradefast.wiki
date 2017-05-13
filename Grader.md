<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

The Grader itself ([gradefast/grader/**grader.py**][grader.py]) controls the grading process.

All the CLI interaction happens through [IOChannels](https://github.com/jhartz/iochannels).

All interaction with the operating system (spawning processes, etc.) happens through the
`hosts` module ([gradefast/**hosts.py**][hosts.py]).
  - `Host` class: an abstract class with several concrete implementations, allowing the user to
    interact with files and run commands on the same machine that GradeFast is running on, or
    possibly a remote machine (not implemented yet)
  - `LocalHost` class: a concrete implementation of `Host` for running commands on and interacting
    with the local machine that GradeFast is running on
    - `LocalWindowsHost`, `LocalMacHost`, `LocalLinuxHost` classes: extensions of `LocalHost` that
      implement operating-system-specific functionality

[grader.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/grader.py
[hosts.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/hosts.py

