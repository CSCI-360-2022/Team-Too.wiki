# Operation: login(userName,password)
Cross References: UC1: Actor Buys a Ticket<br />
Preconditions: Eventgoer has gone to the web app<br />


Postconditions: 
- The user has been authenticated. <br />


# Operation: searchEvents(startDate,endDate)
Cross References: UC1: Actor Buys a Ticket<br />

Preconditions: Eventgoer has registered for an account and has successfully logged in. <br />


Postconditions: 
- The user has been returned a list of events that fall between the dates the user set.<br />


# Operation: selectEvent(eventID)
Cross References: UC1: Actor Buys a Ticket<br />

Preconditions: Eventgoer has been given a list of events, and has clicked on an event they wish to know more about. <br />


Postconditions: 
- The user has been returned the price of the selected event<br />

- The user has been returned the date of the selected event<br />

- The user has been returned available seats of the selected event<br />


# Operation: buyTicket()
Cross References: UC1: Actor buys tickets<br />

Preconditions: Eventgoer has selected the event and number of tickets they wish to purchase<br />


Preconditions: 
- The user is able to use their Stripe account to purchase the correct number of tickets<br />

- The user is emailed an electronic receipt of proof of their purchase<br />

- The system's catalog of tickets is adjusted for the amount of tickets remaining.<br />


# Operation: selectSeat(seatNum)
Cross References: UC3: Actor wants to buy specific seats for tickets<br />

Preconditions: Eventgoer has selected an event, and has selected the number of tickets they wish to purchase.<br />


Postconditions: 
- The user has been returned a seating map of the seats currently available for reservation<br />
- The user makes a selection of seats for reservation, and the system reserves them for the ticket holders<br />


# Operation: Sanitize(SEByDate(startDate,endDate) or Santized(SEByCateogry(CategoryTxt))<br />

Cross Reference: Abuse Case Person Injects SQL<br />

Precondition: SEbyDate() and SEByCategory*( must be submitted first<br />


Postconditions: 
- It'll scrub for any usage of SQL injection. <br />


# Operation:finalizeOrder(totalCost,tickets)
Cross Reference: Misuse Case person accidentally buys too many tickets. <br />

Precondition: must have tickets<br />


Postconditions:
- confirmation() is sent back to cart, confirming order. <br />




***