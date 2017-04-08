<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

These terms are used throughout the GradeFast usage documentation:

- **GradeFast** - The name of the program
- **assignment** - A particular lab, project, etc.
- **submission** - A submission of a particular assignment by a student
- **feedback** - The complete set of scores and comments for a particular submission
- **grade item** - A *grade score* or *grade section*
  - **grade score** - A component of a *submission's* grade that has a point value
  - **grade section** - A list of *grade scores* and other *grade sections*
  - **hint** - A particular reason that a student would gain or lose points for a particular *grade score*.
    Each has a "name" and a "value" (a positive or negative point value). Hints can be checked on and off in
    the *gradebook* for a particular submission. If a hint is enabled for a submission, then the point value
    takes effect and the name is included in the submission's feedback.
- **grade structure** - All the *grade scores* and *grade sections* for a particular assignment
  - For more, see [[Grade Structure]]
- **command structure** - The programs and tests that are run against a submission of an assignment
  - For more, see [[Command Structure]]
- **YAML file** - A file in the [YAML](http://yaml.org/) format that describes the *grade structure*, *command
  structure*, and other configuration for an assignment
  - For more on GradeFast's YAML configuration, see [[YAML Configuration Format]]

