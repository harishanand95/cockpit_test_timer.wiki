Submission type: 
**Request for enhancement (RFE)**

**systemd version using**

 `222`

**Used distribution**

Fedora 23
***


## Feature Request

Currently timer properties like TimersMonotonic, TimersCalendar cannot be set via D-BUS. 
Current method for setting timer involves creating a `.timer` file with all the required properties mentioned in it.
Instead it would be better to have some properties like `TimersCalendar` and `TimersMonotonic` take values via D-BUS after connecting to that timer's D-BUS interface.

 **An example case for TimersCalendar Property** : 

 The function `SetCalendar()` takes 1st parameter as `"OnCalendar"` and 2nd parameter like `"daily"`, `"weekly"` and like wise to set Timer's calendar property.

 **An example case for TimersMonotonic Property** : 

The function `SetBootUsec()` takes an integer input (in usec) like for example `900000000` for 15mins.

The function `SetUnitActiveUSec()` takes an integer input (in usec) like for example `900000000` for 15mins.

Having some timer properties (esp calendar, OnBootUsec and OnUnitActiveUsec) to be set via D-BUS through a method would help both developers and users.

**Use Case**:
 I will be developing timer support for cockpit. Approach I have now is to create .timer files with hard coded parameter values. It would be nice to have few methods in D-BUS that sets possibly calendar, OnBootUsec, OnUnitActiveUSec value.

Some other example use cases are :
  * Alfred works as a system administrator. He makes a backup of the file servers data every night. He now wants backup only on a weekly basis. He could change/set timer from `daily` to `weekly` by using SetCalendar(). 
  * Jon wants to run application which is not really crucial for his work so he doesn't want it to slow down boot process. He wants to run existing unit one hour after system start. SetBootUsec() could help him set that time.

**Note**: This additional functionality was not found in the TODO list of systemd. https://github.com/systemd/systemd/blob/master/TODO
