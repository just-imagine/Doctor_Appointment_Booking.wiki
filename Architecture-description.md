# Architecture description

The doctor appointment booking is  based on two software architectures which are the client-server architecture and the event driven architectures.

## Client-Server
The  application relies on a database which has stored information about different days and the relevant bookings for the day.The application acts as a client and the mysql based database acts as a server.The database waits for a query from the application. The calendar triggers a database query when one of the following actions occurs, a day is selected to view a daily schedule ,viewing of time slots , cancellation of a booking or blocking of a time slot. The database then tries the query and returns the output to the client the output varies depending on the trigger event.A picture is attached below

![ClientServer](https://user-images.githubusercontent.com/47748901/55692674-74c6aa80-59aa-11e9-96d2-8121a09c428a.png)
 
## Event-driven
The  application has event driven architecture, the event driven architecture lies in the interaction of the application with user, the calendar has event listeners such as on click listener, on scroll listener which trigger certain app reactions when they occur.


