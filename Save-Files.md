<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

As you grade, GradeFast will automatically save its state in a save file. By default, it creates a
file in the same place as the YAML file called `<yaml filename>.save.data`, although you can change
this using the `--save-file` command line argument.

The data stored in the save file includes:

- The list of submissions
- The grades, comments, and feedback for those submissions
- The current state of the grade structure (if it has been modified, e.g. to add or edit a hint)
- Logs for each submission

When GradeFast starts, if a save file already exists, it will attempt to load data from the save
file. However, if the data in the save file doesn't line up with the YAML file, it can cause
issues.

- It's okay to modify anything in the `commands` or `config` sections of the YAML file, since none
  of the data stored in the save file depends on that.
- If you modify any part of the `grades` section in the YAML file, GradeFast will detect that it is
  different from what it was when the save file was written, and will ask you what you want to do.
  You can either:
    1. Use the latest grade structure from the YAML file. If you do this, GradeFast will discard
       *all* scores, comments, etc. for existing submissions.
    1. Use the grade structure saved in the save file. If you do this, GradeFast will keep the
       scores, comments, etc. for the existing submissions (from the save file)

## Save File Format

The contents of the save file are written using the [`shelve`][shelve] module, which uses
[`dbm`][dbm] and [`pickle`][pickle] under the hood. This leads to several limitations:

- Save files are NOT guaranteed to be compatible from one machine to another! In particular, save
  files generated on one operating system will most likely not work on another. For more
  information, [do some research][dbm research] on the [`dbm`][dbm] module.
- Specially crafted save files **could execute arbitrary Python code**! This is because it uses
  [`pickle`][pickle] to serialize data. **Never load save files from sources you don't trust!**

[shelve]: https://docs.python.org/3/library/shelve.html
[dbm]: https://docs.python.org/3/library/dbm.html
[pickle]: https://docs.python.org/3/library/pickle.html
[dbm research]: http://stupidpythonideas.blogspot.com/2014/01/dbm-not-just-for-unix.html

