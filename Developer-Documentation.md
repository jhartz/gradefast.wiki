First, did you read the [[FAQ]] and the [[Usage Documentation]]?

GradeFast is organized into 3 major components:

- **grader** - Runs the CLI and controls the grading process (see [[Grader]])
- **gradebook** - Stores and facilitates editing of the submissions' scores, comments, feedback, etc. (see [[GradeBook]])
  - **gradebook server** - The Python (Flask) server
  - **gradebook client** - The HTML/JavaScript web interface
- **event manager** - Handles communication between the grader and the gradebook (see [[Event Manager]])
