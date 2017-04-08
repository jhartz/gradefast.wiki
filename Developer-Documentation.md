<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

First, did you read the [[FAQ]] and the [[Usage Documentation]]?

GradeFast is organized into 3 major components:

- [[Grader]] - Runs the CLI and controls the grading process
- [[GradeBook]] - Stores and facilitates editing of the submissions' scores, comments, feedback, etc.
- [[Event Manager]] - Handles communication between the grader and the gradebook

GradeFast also relies on these libraries in external repositories:

- [PyProvide](https://github.com/jhartz/pyprovide) for dependency injection
  (please read through this repository's README before exploring GradeFast's source code)
- [IOChannels](https://github.com/jhartz/iochannels) for flexible, thread-safe CLI-based I/O

