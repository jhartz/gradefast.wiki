<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

Communication between the Grader and the GradeBook happens through events sent through the Event
Manager. This is all handled in [gradefast/**events.py**][events.py], which includes:

- `Event`: an interface for event classes
- `EventHandler`: an interface for event handler classes
- `EventManager`: a class that handles registering event handlers and dispatching events

Both the Grader and the GradeBook define event handlers for events that they can accept in files
called eventhandlers.py
([grader version][grader/eventhandlers.py]; [gradebook version][gradebook/eventhandlers.py]).

[events.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/events.py
[grader/eventhandlers.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/grader/eventhandlers.py
[gradebook/eventhandlers.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/gradebook/eventhandlers.py

