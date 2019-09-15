# Automatic Class Schedule Creator

tldr; Users give a lists of classes and other schduled events (work) and get a list of possible schedules.

Creating a class schedule can be very difficult. One has to take into account many different factors such as:
* different sections
* prefferred professors
* fulfilling GE credits
* work schedules, free time
* sleeping in

Balancing all of these priorities to find an ideal schedule is very important, but very diificult given the rather clunky interfaces. An automatic scheduler can be used to take into account these constraints and produce a list of ideal schedules, from which the end user can then select their prefferred final schedule.

Byu hosts the list of classes by department and name for each semester. They also have information on GE requirements, both of which can be easily parsed from the web.

The frontend would be in javascript, probably within an Angular or react framework. The backend could be in any technology, but node or python would probably be easiest for parsing web data.