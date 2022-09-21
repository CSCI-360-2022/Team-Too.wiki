Operation: login(userName,password)
Cross References: UC1: Actor Buys a Ticket
Preconditions: Eventgoer has gone to the web app

Postconditions: - The user has been authenticated. 

Operation: searchEvents(startDate,endDate)
Cross References: UC1: Actor Buys a Ticket
Preconditions: Eventgoer has registered for an account and has successfully logged in. 

Postconditions: - The user has been returned a list of events that fall between the dates the user set.

Operation: selectEvent(eventID)
Cross References: UC1: Actor Buys a Ticket
Preconditions: Eventgoer has been given a list of events, and has clicked on an event they wish to know more about. 

Postconditions: - The user has been returned the price of the selected event
                - The user has been returned the date of the selected event
                - The user has been returned available seats of the selected event

***