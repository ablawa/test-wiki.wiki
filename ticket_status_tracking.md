The processor responsible for tracking the ticket.
Overwrites the status of the ticket to the person who pushed ticket from 'In progress' to 'Peer Review'. Saves the data only for the domain 'gforces.pl. Adds up the number of passes through the ticket 'Peer-check' and 'Code-Check'.

### AWS Lambda
Name Lambda function: **hrTicketStatusTracking**, can be found at:

[https://eu-west-1.console.aws.amazon.com](https://eu-west-1.console.aws.amazon.com/lambda/home?region=eu-west-1#/functions/hrTicketStatusTracking) .

### Amazon DynamoDB Datebase


Related tables:

* **hrTicketStatusTracking** ([https://eu-west-1.console.aws.amazon.com/dynamodb/](https://eu-west-1.console.aws.amazon.com/dynamodb/home?region=eu-west-1#tables:selected=hrTicketStatusTracking))
 * Ticket (key)
 * User
 * Full_Name
 * Current_Ticket_Status
 * Timestamp
 * Number_Peer_Review
 * Number Code_Review

* **hrTimelineHistory** ([https://eu-west-1.console.aws.amazon.com/dynamodb/](https://eu-west-1.console.aws.amazon.com/dynamodb/home?region=eu-west-1#tables:selected=hrTimelineHistory))
 * User (key)
 * Timestamp (key)
 * Ticket
 * Ticket_Title
 * Current_Ticket_Status.