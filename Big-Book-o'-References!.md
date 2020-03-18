## Complexity and software engineering
"The purpose of software engineering is to control complexity, not to create it." - Dr. Pamela Zave

## Logging

"...you don't want to create a tight coupling between the domain model and a logger component. What you can do to log from the domain model is inject a logger interface in the model classes but keep the implementation of the logger in the infrastructure project." (pg. 214)
_Microsoft .NET: Architecting Applications for the Enterprise (2nd Edition)_
_Dino Esposito, Andrea Saltarello_

"...when we take the trouble to describe runtime reporting in the caller's terms...wen end up with more useful logs. We also find that we end up with the logging infrastructure clearly isolated, rather than scattered throughout the code, which makes it easier to work with." (pg. 226)
_Growing Object-Orientated Software, Guided By Tests_
_Steve Freeman, Nat Pryce_

"Support logging (errors and info) is part of the user interface of the application. These messages are intended to be tracked by support staff...to diagnose a failure or monitor the progress..." (pg. 233)
_Growing Object-Orientated Software, Guided By Tests_
_Steve Freeman, Nat Pryce_

"Diagnostic logging (debug and trace) is infrastructure for programmers. These messages should not be turned on in production because they're intended to help the programmers what;s going on inside of the system they're developing." (pg. 233)
_Growing Object-Orientated Software, Guided By Tests_
_Steve Freeman, Nat Pryce_

"Support logging should be test-driven from somebody's requirements, such as auditing or failure recovery." (pg. 234)
"Diagnostic logging...is driven by the programmers' need for fine-grained tracking of that's happening in the system. (pg. 234)
_Growing Object-Orientated Software, Guided By Tests_
_Steve Freeman, Nat Pryce_

"You can see a lot just by observing" - Yogi Berra