# Operation: login(userName,password)
Cross References: UC1: Actor Buys a Ticket
Preconditions: Eventgoer has gone to the web app

Postconditions: - The user has been authenticated. 

# Operation: searchEvents(startDate,endDate)
Cross References: UC1: Actor Buys a Ticket
Preconditions: Eventgoer has registered for an account and has successfully logged in. 

Postconditions: - The user has been returned a list of events that fall between the dates the user set.

# Operation: selectEvent(eventID)
Cross References: UC1: Actor Buys a Ticket
Preconditions: Eventgoer has been given a list of events, and has clicked on an event they wish to know more about. 

Postconditions: - The user has been returned the price of the selected event
                - The user has been returned the date of the selected event
                - The user has been returned available seats of the selected event

# Operation: buyTicket()
Cross References: UC1: 
Preconditions: Eventgoer has selected the event and number of tickets they wish to purchase

Preconditions: - The user is able to use their Stripe account to purchase the correct number of tickets
               - The user is emailed an electronic receipt of proof of their purchase
               - The system's catalog of tickets is adjusted for the amount of tickets remaining.

# Operation: selectSeat(seatNum)
Cross References: UC3: Actor wants to buy specific seats for tickets
Preconditions: Eventgoer has selected an event, and has selected the number of tickets they wish to purchase.

Postconditions: - The user has been returned a seating map of the seats currently available for reservation
                - The user makes a selection of seats for reservation, and the system reserves them for the ticket holders

# Operation: Sanitation()
Cross Reference: Abuse Case Person Injects SQL
Precondition: login() or SearchEvents() must be submitted first

Postconditions: - It'll scrub for any usage of SQL injection. 

# Operation:finalizeOrder()
Cross Reference: Misuse Case person accidentally buys too many tickets. 
Precondition: confirmOrder() function must be used first

Postconditions: confirmation() is sent back to cart, confirming order. 



***