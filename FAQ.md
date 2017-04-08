<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

### How does GradeFast handle path separators?

To make GradeFast YAML configuration files more platform-agnostic, whenever specifying a file path, GradeFast expects **forward slashes** (`/`), NEVER backslashes (`\`), *even on Windows.*

There is rarely a reason to specify an absolute path in the YAML configuration file, which means that this approach actually works well. GradeFast will automatically convert the paths to what is expected by the underlying operating system when necessary.

From a developer's point of view, the [[Grader]] is platform-agnostic. The actual conversion (when calling OS-level functions) is done by the appropriate subclass of GraderOS.
