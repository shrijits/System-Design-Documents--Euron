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

Capacity estimation helps determine the infrastructure, processing power, storage and network resources required to support expected application traffic.
3.1 User and Order Assumptions
Parameter	Assumption
Monthly Active Users (MAU)	500,000
Daily active user percentage	20%
Percentage of daily users placing orders	40%
Orders per ordering customer	1
Days per year	365
Seconds per day	86,400
3.2 Daily Active Users and Orders
Metric	Calculation	Result
Daily Active Users (DAU)	500,000 × 20%	100,000
Daily Orders	100,000 × 40%	40,000
3.3 Request-Count Assumptions
To estimate the total number of daily API requests, the following assumptions are considered.

Customer requests

Each daily active customer generates an average of 20 API requests per day, covering activities such as:
- Searching for restaurants.
- Browsing menus.
- Adding or removing cart items.
- Placing orders and processing payments.
- Tracking delivery status.
Restaurant and delivery partner requests

Each order generates an average of 4 additional API requests for status updates.
- Order accepted.
- Food ready for pickup.
- Order picked up.
- Order delivered.
Peak traffic assumption

During lunch and dinner hours, traffic is assumed to reach 10 times the average request rate.
3.4 Daily Requests and RPS Calculation
Metric	Calculation	Result
Customer requests	100,000 × 20	2,000,000
Restaurant and delivery updates	40,000 × 4	160,000
Total daily requests	2,000,000 + 160,000	2,160,000
Average RPS	2,160,000 ÷ 86,400	25 RPS
Peak RPS	25 × 10	250 RPS
RPS stands for Requests Per Second.

The number of seconds in a day is calculated as:

24 × 60 × 60 = 86,400 seconds

The application should be designed to handle an estimated peak workload of 250 requests per second during busy meal hours.
3.5 Storage and Bandwidth Estimation
The following additional assumptions are considered.
- Average storage per order = 5 KB.
- Average API request and response combined = 10 KB.
- 1 KB = 1,000 bytes.
- 1 byte = 8 bits.
- 1 GB = 1,000,000,000 bytes.
Metric	Calculation	Result
Annual orders	40,000 × 365	14,600,000
Annual storage	14,600,000 × 5 KB	73 GB
Average bandwidth	25 × 10 KB × 8	2 Mbps
Peak bandwidth	2 Mbps × 10	20 Mbps
Storage estimates include order details, individual food items and delivery status history. Additional storage for images, database indexes, backups and application logs is excluded.

Bandwidth estimates cover API traffic and exclude food images, map data and third-party payment traffic.

Example: The application should handle 250 requests per second during peak meal hours.

4). Two Building Blocks -
Which technical components help build the application?
Building block	Purpose	Example
Database	Stores persistent data reliably	Customer details, orders, payment records and delivery history
Cache	Temporarily stores frequently accessed data for faster retrieval	Restaurant menus, popular dishes and prices
Database example: PostgreSQL or MySQL.
