Currently timer properties like Unit, TimersMonotonic, TimersCalendar cannot be set via dbus. Having a SetProperties() method in timer that sets these properties via dbus can help applications create timer easily.

Current method for setting timer involves creating a .timer file with all the required properties mentioned.
Instead properties like TimersMonotonic and TimersCalendar could be set via dbus after connecting to that timer interface.

