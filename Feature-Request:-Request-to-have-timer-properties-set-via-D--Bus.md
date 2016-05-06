Submission type: 
**Request for enhancement (RFE)**

**systemd version using**

 `222`

**Used distribution**

Fedora 23
***


## Feature Request

Currently timer properties like TimersMonotonic, TimersCalendar cannot be set via dbus. 
Current method for setting timer involves creating a `.timer` file with all the required properties mentioned in it.
Instead it would be better to have some properties like `TimersCalendar` and `TimersMonotonic` take values via D-Bus after connecting to that timer interface.

 **An example case for TimersCalendar Property** : 

A function like `SetCalendar()` that takes 1st parameter as `"OnCalendar"` and 2nd parameter like `"daily"`, `"weekly"` etc to set Timer's calendar property.

 **An example case for TimersMonotonic Property** : 

A function like `SetBootUsec()` that takes an integer input (in usec) like for example `900000000` for 15min.


It would be nice to have some of these parameters (esp calendar and OnBootUsec) to be set via dbus through a method.

Use Case:
 I will be developing timer support for cockpit. Approach I have now is to create .timer files with hard coded parameter values. It would be nice to have a methods in D-Bus that sets possibly calendar and OnBootUsec value.