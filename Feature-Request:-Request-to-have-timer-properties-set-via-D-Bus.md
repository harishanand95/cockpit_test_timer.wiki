Currently timer properties like Unit, TimersMonotonic, TimersCalendar cannot be set via dbus. Having a SetProperties() or a similar method in timer that sets these properties via dbus can help applications create timer easily.



Current method for setting timer involves creating a .timer file with all the required properties mentioned.
Instead properties of TimersMonotonic and TimersCalendar could be set via dbus after connecting to that timer interface.

The .timer file gets [timer] parameters like     OnCalendar=weekly, OnCalendar=daily, OnBootSec=10min, OnUnitInactiveSec=1h, AccuracySec=1h     mentioned in it. 

It would be nice to have these parameter set via dbus through a method.