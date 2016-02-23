Procesor odpowiedzialny za historie ticketa oraz zliczający liczbę przejść przez 'Peer-Check' oraz 'Code-Check'.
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