Within the GradeFast documentation and source code, "grade structure" and "grade item" are referenced often.

**grade structure**: A list of grade items and other grade structures

**grade item**: An actual section of the grade

NOTE: Many of the strings in this section are parsed as Markdown, which means
that *not all HTML is escaped*. This is marked below as: **Markdown**

### Grade Items

A grade item is a dictionary with the following elements:

 - `name` *(string; required; * ** *Markdown* ** *)* - The name of the grade item.
 - `disabled` *(boolean; optional)* - Whether this grade item is disabled by
   default.
 - `points` *(int; required)* - The amount of points that this grade item is
   worth.
 - `point hints` *(list; optional)* - A list of common reasons for gaining extra
   points or losing points on this grade item. This assists the grader when
   determining the points. Each list item is a dictionary with a "name"
   *(string; **Markdown**)* and a "value" amount *(int)*. To indicate losing
   points, the value should be a negative number. * **NOTE:** Unlike
   `section deductions` (below), these values are not used to calculate actual
   scores; they are only used for feedback.*
- `default points` *(int; optional)* - The default amount of points. If not
  provided, defaults to `points`.
- `default comments` *(string; optional; **Markdown**)* - Default comments for
  this grade item. If not specified, defaults to `""`.
- `note` or `notes` *(string; optional; **Markdown**)* - Any notes for the
  grader. These show up in the gradebook interface, but are never added to the
  feedback that is meant for the owner of the submission.

### Grade Structures

A grade structure is a dictionary with the following elements:

 - `name` *(string; required; **Markdown**)* - The name of this grade structure.
 - `disabled` *(boolean; optional)* - Whether this section is disabled by default.
 - `grades` *(list; required)* - A list of other grade items and/or grade structures.
 - `section deductions` *(list; optional)* - A list of reasons for points being deducted from this grade structure. Each list item is a dictionary with a "name" *(string; **Markdown**)* and a "minus" amount *(int)*. * **NOTE:** Unlike `point hints` above, these ARE used in both calculating the score AND feedback!*
 - `deduct percent if late` *(int; optional)* - A value from `0` to `100` that indicates how much to deduct from this section if the submission is marked as late.
 - `note` or `notes` *(string; optional; **Markdown**)* - Any notes for the grader. These show up in the gradebook interface, but are never added to the feedback that is meant for the owner of the submission.

### Section Deductions vs. Point Hints

Point hints are available on individual grade items. They are only hints; they
automatically update the point value when they are selected and deselected in
the gradebook, but the user is free to change the point value at will for a
grade item. The point value is what matters in the end, not the point hints.
(If a point hint is checked, though, it will show up in the feedback.)

Section deductions affect the section score. Unlike point hints, they are
always negative (always deductions).
