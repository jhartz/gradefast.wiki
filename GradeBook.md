<!--
vim: colorcolumn=100:tabstop=2:shiftwidth=2:expandtab:smarttab
===================================================================================================
-->

The GradeFast gradebook has 2 components:

## GradeBook Server - The Python (Flask) server

This is implemented in [gradefast/gradebook/**gradebook.py**][gradebook.py], with a little help
from [gradefast/gradebook/**grades.py**][grades.py], which handles the actual grade calculations
and generates the feedback for a submission.

The actual grade calculation and feedback generation is handled by `SubmissionGrade` and related
classes from [gradefast/**grades.py**][grades.py], which is accessible through the
`SubmissionManager` ([gradefast/**submissions.py**][submissions.py]).

[gradebook.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/gradebook/gradebook.py
[grades.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/grades.py
[submissions.py]: https://github.com/jhartz/gradefast/blob/master/gradefast/submissions.py

## GradeBook Client - The HTML/JavaScript web interface

The gradebook client is implemented using [React]. All of its source code is in the
[gradefast/gradebook/static/][static] folder.

Each client is assigned a unique client ID, which the client knows from the start because it is
written directly into its HTML (see the [client HTML template]).

[React]: https://facebook.github.io/react/
[static]: https://github.com/jhartz/gradefast/tree/master/gradefast/gradebook/static
[client HTML template]: https://github.com/jhartz/gradefast/blob/master/gradefast/gradebook/templates/gradebook.html

### Communication

The server and client communicate through a mixture of AJAX requests and HTML5 [Server-Sent Events]
(the "events stream", or "client updates" to avoid confusion with the [[Event Manager]] that
handles communication between the Grader and the GradeBook).

- Server-to-Client: Uses the events stream (client updates)
- Client-to-Server: Uses AJAX requests

[Server-Sent Events]: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events

### Authentication

When a new client first opens, it must authenticate itself with the server first, before it can get the keys needed to access or update data. The GradeBook server uses the [[Event Manager]] to send an `AuthRequestedEvent`, which will trigger the Grader to prompt the user doing the grading. If the user accepts, then the Grader sends an `AuthGrantedEvent` back to the GradeBook, which will then send authentication keys to the client.

```
Client                  Server                  User (CLI prompt)

      "_events" request
    --------------------->

       (events stream)
    <---------------------

     "_auth" AJAX request
    --------------------->

                             AuthRequestedEvent
                            --------------------->

                             AuthGrantedEvent
                            <---------------------

     "auth" event*
    <---------------------

     "_update" AJAX request
     for initial submission
    --------------------->

     "update" event
    <---------------------

     "_update" AJAX request
    --------------------->

     "update" event
    <---------------------

     etc...


* The "auth" event sent from the server to the client includes:
    "data key" (used for accessing CSV, JSON, etc. exports)
    "update key" (used for sending points, feedback, etc to the server)
```
