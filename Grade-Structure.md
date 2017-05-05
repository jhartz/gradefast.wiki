<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

Within the GradeFast documentation and source code, "grade section" and "grade score" are
referenced often.

**grade section**: A list of grade scores and other grade sections

**grade score**: An actual section of the grade that has a point value

NOTE: Many of the strings in this section are parsed as Markdown, which means that _not all HTML
is escaped_. This is marked below as: **Markdown**

### Grade Score

A grade score is a dictionary with the following elements:

- `name` _(string; required; **Markdown**)_ - The name of the grade score.
- `points` _(number; required)_ - The amount of points that this grade score is worth.
- `hints` _(list; optional)_ - A list of common reasons for gaining extra points or losing points
  on this grade score. This assists the grader when determining the points. Each list item is a
  dictionary with a "name" _(string; **Markdown**)_ and a "value" amount _(number)_. To indicate
  losing points, the value should be a negative number.
- `default enabled` _(boolean; optional)_ - Whether this grade score is enabled by default. If not
  specified, defaults to `true`.
- `default score` _(number; optional)_ - The default score. If not provided, defaults to `points`.
- `default comments` _(string; optional; **Markdown**)_ - Default comments for this grade score.
  If not specified, defaults to `""`.
- `note` or `notes` _(string or list; optional; **Markdown**)_ - Any notes for the grader. These
  show up in the gradebook interface, but are never added to the feedback for the student.

### Grade Section

A grade section is a dictionary with the following elements:

- `name` _(string; required; **Markdown**)_ - The name of this grade section.
- `grades` _(list; required)_ - A list of other grade scores and/or grade sections.
- `hints` _(list; optional)_ - A list of reasons for points being added or deducted from this
  grade section. Each list item is a dictionary with a "name" _(string; **Markdown**)_ and a
  "value" amount _(number)_. To indicate losing points, the value should be a negative number.
- `default enabled` _(boolean; optional)_ - Whether this grade section is enabled by default. If
  not specified, defaults to `true`.
- `deduct percent if late` _(number; optional)_ - A value from `0` to `100` that indicates how
  much to deduct from this section if the submission is marked as late.
- `note` or `notes` _(string or list; optional; **Markdown**)_ - Any notes for the grader. These
  show up in the gradebook interface, but are never added to the feedback for the student.

### Example

For an example, see the [[YAML Configuration Format|YAML-Configuration-Format]] wiki page
("grades" section of the YAML file).

