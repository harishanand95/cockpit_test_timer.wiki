Submission type: 
**Request for enhancement (RFE)**

**systemd version using**

 `222`

**Used distribution**

Fedora 23

**Feature Request**

Currently timer properties in TimersMonotonic, TimersCalendar cannot be set via dbus. 
Current method for setting timer involves creating a `.timer` file with all the required properties mentioned.
Instead properties for `TimersCalendar` and `TimersMonotonic` could take values via dbus after connecting to that timer interface.

An example case for TimersCalendar Property : 

A function like SetCalendar() that takes 1st parameter as "OnCalendar" and 2nd parameter like "daily", "weekly" etc to set Timer's calendar property.

An example case for TimersMonotonic Property : 

A function like SetBootUsec() that takes an integer input (in usec) like for example `900000000` 

It would be nice to have some of these parameters (esp calendar and OnBootUsec) to be set via dbus through a method.
