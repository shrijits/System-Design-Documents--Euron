Uploaded file is a System Design cument of a Food Delivery application - Ownly.
Here the numbers and calculations are based on the assumptions. Aim is to create a basic System design document to ananlyze the application for

1). Functional Requirements (FR) - 
What should the application do?

These define the features and functionalities that the application must provide.
- Search restaurants and view menus.
- Add or remove items from the cart.
- Place orders and make payments.
- Allow restaurants to accept or reject orders.
- Track food delivery in real time.
Example: A customer should be able to order a any food using the application.

2). Non-Functional Requirements (NFR) - 
How well should the application perform?

These define the quality, performance and reliability of the application.
Requirement	Meaning	Example
Latency	How quickly the system responds	95% of menu requests within 300 ms
Availability	How often the system is operational	99.9% monthly uptime
Consistency	Maintaining correct and reliable data	No duplicate orders or payments when retrying

3). Capacity Requirements- 

How much workload should the application handle?

Capacity estimation helps determine the infrastructure, storage and network resources required.

Based on our assignment's assumptions:
Metric	Calculation	Result
Daily active users	500,000 × 20%	100,000
Daily orders	100,000 × 40%	40,000
Daily requests	2,000,000 + 160,000	2,160,000
Average RPS	2,160,000 ÷ 86,400	25
Peak RPS	25 × 10	250
Annual storage	40,000 × 365 × 5 KB	73 GB
Average bandwidth	25 × 10 KB × 8	2 Mbps
Peak bandwidth	2 × 10	20 Mbps
RPS means requests per second.
86,400 is the number of seconds in a day (24 × 60 × 60).

Example: The application should handle 250 requests per second during peak meal hours.

4). Two Building Blocks -
Which technical components help build the application?
Building block	Purpose	Example
Database	Stores persistent data reliably	Customer details, orders, payment records and delivery history
Cache	Temporarily stores frequently accessed data for faster retrieval	Restaurant menus, popular dishes and prices
Database example: PostgreSQL or MySQL.
