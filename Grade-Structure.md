Within the GradeFast documentation and source code, "grade structure" and
"grade item" are referenced often.

**grade structure**: A list of grade items and other grade structures

**grade item**: An actual section of the grade

NOTE: Many of the strings in this section are parsed as Markdown, which means
that _not all HTML is escaped_. This is marked below as: **Markdown**

### Grade Items

A grade item is a dictionary with the following elements:

 - `name` _(string; required; **Markdown**)_ - The name of the grade item.
 - `disabled` _(boolean; optional)_ - Whether this grade item is disabled by
   default.
 - `points` _(int; required)_ - The amount of points that this grade item is
   worth.
 - `point hints` _(list; optional)_ - A list of common reasons for gaining
   extra points or losing points on this grade item. This assists the grader
   when determining the points. Each list item is a dictionary with a "name"
   _(string; **Markdown**)_ and a "value" amount _(int)_. To indicate losing
   points, the value should be a negative number. _**NOTE:** Unlike
   `section deductions` (below), these values are not used to calculate actual
   scores; they are only used for feedback._
- `default points` _(int; optional)_ - The default amount of points. If not
  provided, defaults to `points`.
- `default comments` _(string; optional; **Markdown**)_ - Default comments for
  this grade item. If not specified, defaults to `""`.
- `note` or `notes` _(string; optional; **Markdown**)_ - Any notes for the
  grader. These show up in the gradebook interface, but are never added to the
  feedback that is meant for the owner of the submission.

### Grade Structures

A grade structure is a dictionary with the following elements:

 - `name` _(string; required; **Markdown**)_ - The name of this grade structure.
 - `disabled` _(boolean; optional)_ - Whether this section is disabled by
   default.
 - `grades` _(list; required)_ - A list of other grade items and/or grade
   structures.
 - `section deductions` _(list; optional)_ - A list of reasons for points being
   deducted from this grade structure. Each list item is a dictionary with a
   "name" _(string; **Markdown**)_ and a "minus" amount _(int)_. _**NOTE:**
   Unlike `point hints` above, these ARE used in both calculating the score AND
   feedback!_
 - `deduct percent if late` _(int; optional)_ - A value from `0` to `100` that
   indicates how much to deduct from this section if the submission is marked
   as late.
 - `note` or `notes` _(string; optional; **Markdown**)_ - Any notes for the
   grader. These show up in the gradebook interface, but are never added to the
   feedback that is meant for the owner of the submission.

### Section Deductions vs. Point Hints

Point hints are available on individual grade items. They are only hints; they
automatically update the point value when they are selected and deselected in
the gradebook, but the user is free to change the point value at will for a
grade item. The point value is what matters in the end, not the point hints.
(If a point hint is checked, though, it will show up in the feedback.)

Section deductions affect the section score. Unlike point hints, they are
always negative (always deductions).

### Example

For an example, see the [[YAML Format wiki page|YAML-Format]] ("grades" section of the YAML file).
