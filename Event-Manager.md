<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

Communication between the Grader and the GradeBook happens through events sent through the Event
Manager. This is all handled in [gradefast/**events.py**][events.py], which includes:

- `Event`: an interface for event classes
- `EventHandler`: an interface for event handler classes
- `EventManager`: a class that handles registering event handlers and dispatching events

Many classes define their own event handlers as simple functions; this is usually set up in their
constructors. The GradeBook defines its event handlers in
[gradefast/gradebook/**eventhandlers.py**][gradebook/eventhandlers.py].

[events.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/events.py
[gradebook/eventhandlers.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/gradebook/eventhandlers.py

