### How does GradeFast handle path separators?

To make GradeFast YAML configuration files more platform-agnostic, whenever specifying a file path, GradeFast expects **forward slashes** (`/`), NEVER backslashes (`\`), *even on Windows.*

There is rarely a reason to specify an absolute path in the YAML configuration file, so this approach works well. GradeFast will automatically convert the paths to what is expected by the underlying operating system when necessary.

From a developer's point of view, the Grader ([grader.py][1]) is platform-agnostic. The actual conversion (when calling OS-level functions) is done by the appropriate subclass of GraderOS ([graderos.py][2]).

[1]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/grader.py
[2]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/graderos.py
