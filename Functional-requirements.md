System must keep user’s and hotel’s data in sqlite database, provide an interface to select hotel, to book a selected hotel room, to accept selection. Also it must provide interface to select transport and rode to hotel. System must include opportunity to register and log in.
## Use Case diagrams
First step of application using:
![](https://github.com/tp2020/labrabota10gruppa1-dvd/blob/master/doc/diagrams/Use%20Case%20diagrams/Diagram%20of%20login%20Use%20Case%20diagram.png)
Functionality of the app:
![](https://github.com/tp2020/labrabota10gruppa1-dvd/blob/master/doc/diagrams/Use%20Case%20diagrams/Diagram%20of%20reservation%20Use%20Case%20diagram.png)
## Scenarios:
### Scenario of login the system:
1.	Preconditions: 
Application must be start.
2.	Main scenario:
User enters his login and password, system checks its validity (E-1). If login or password is incorrect, system provides opportunity to try again or register.
3.	Alternative scenarios:
E-1: Login or password is incorrect. User must repeat enter, register or log out of the application
E-2: User can log out of the application.
4.	Postconditions:
If login and password are correct, application provides access to the system.
### Scenario of register:
1.	Preconditions:
Application must be start.
2.	Main scenario:
User enters his login, password, repeats his password and enter email. System checks its validity (E-1). If something is incorrect, system provides opportunity to try again.
3.	Alternative scenarios:
Something is incorrect. User must try again, login, or log out of the application.
4.	Postconditions:
If all is correct, the system adds new user to database and provides access to the system.
### Scenario of booking a room:
1.	Preconditions:
User must log in the system.
2.	Main scenario:
User selects hotel, selects a room, confirms the reservation. Then he select a route to the hotel on the map and type of transport he like. System shows him price and selected items.
3.	Alternative scenarios:
E-1: There are no rooms in selected hotel. Then system provides opportunity to select another hotel.
E-2: There are no routes to destination. Then system provides opportunity to choose another route.
E-3: Reservation is not confirmed. Seeing that user can select another hotel or rooms or route.
4.	Postconditions: 
System adds new reservation to the database.
