Submission type: 
**Request for enhancement (RFE)**

**systemd version using**

 `222`

**Used distribution**

Fedora 23

**Feature Request**

Currently timer properties like Unit, TimersMonotonic, TimersCalendar cannot be set via dbus. Having a SetProperties() or a similar method in timer dbus would be helpful for applications to create timer easily.


Current method for setting timer involves creating a `.timer` file with all the required properties mentioned.
Instead properties like `TimersMonotonic` and `TimersCalendar` could be set via dbus after connecting to that timer interface.

The .timer file gets `[Timer]` parameters like `OnCalendar=weekly`, `OnCalendar=daily`, `OnBootSec=10min`, `OnUnitInactiveSec=1h`, `AccuracySec=1h` mentioned in it. 

It would be nice to have these parameter values can be set via dbus through a method.