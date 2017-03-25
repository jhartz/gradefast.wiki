## Terminology

Also see the list of terminology in the [[Usage Documentation]].

These terms are used throughout the GradeFast CLI and web interface, the GradeFast documentation, and the GradeFast source code.

- **grader** - Runs the CLI and controls the grading process (see [[Grader]])
- **gradebook** - Stores and facilitates editing of the submissions' scores, comments, feedback, etc. (see [[GradeBook]])
  - **gradebook server** - The Python (Flask) server
  - **gradebook client** - The HTML/JavaScript web interface
- **event manager** - Handles communication between the grader and the gradebook (see [[EventManager]])
