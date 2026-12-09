# Team JERM | Hair Salon Portfolio

**Course:** CSC-427 – Fall 2026  
**Project:** Hair Salon Management Application  
**Team:** JERM  
**Authors:** Michael Ferraro, Ruddy Araujo Ramirez, Jacob Amey, Julie Ray, Eden Nozier

## 2: Description / Metaphor
**SalonApp is a hair salon management application designed to simplify appointment scheduling and daily salon operations. It provides customers, stylists, and administrators with a centralized system to manage appointments, customer profiles, and rewards, making the salon experience more organized and efficient.**

## 3: High-Level Requirements

### User Stories

| Requirement | User Story |
| --- | --- |
| Must be a spot for registering a new account. | Customers must be able to create a customer account. |
| Must be a spot for logging in. | Customers, admins and hairdressers must be able to login. |
| Must be able to select a preferred authentication method between (phone, auth app or email). | Customers, admins and hairdressers must select and set up their preferred authentication method |
| Must be able to authenticate using their preferred method | Customers, admins and hairdressers must authenticate after logging with their preferred method |
| Must be able to make an appointment | Customers, Hairdressers, Admin must be able to set an appointment |
| Must be able to see which hairdresses are available. | Customers, Hairdressers, Admin must be able to see which hairdressers are available. |
| Must be able to cancel appointment | Customers, Hairdressers, Admin must be able to cancel an appointment |
| Must be able to change availability | Admin, Hairdressers must be able to change their availability. |
| Must be able to access user information | Admins and Customer |
| Must be able to change their own password | Admins, Customers, Hairdressers must be able to login and change their password. |
| Must show booking confirm message with name, date, hairdresser | Customers must be given a confirmation message that shows their name, the date/time of appointment and the hairdresser that will be working with them. |
| Must display an error message is password is not right when logging in. | Customers, admin, and hairdressers must get shown an error message if incorrect username or password is entered |
| Must display an error message if passwords do not match when creating an account. | Customers, admin, and hairdressers must get shown an error message if passwords do not match when creating their account |
| Must be able to create / delete hairdresser accounts. | Admins must have access to be able to create and delete hairdresser accounts |
| Must be able to view a list of services. | Customers, hairdressers and admins must be able to view a list of services. |
| Must be a running total of reward points | Admin, customers must be able to see the amount of reward points for each customer |
| Must be database for storing all relational information | Admin must be able to make SQL inquiries, updates and injections |

### Use Cases

_To be added._

### Use Case Diagrams (UC-0 – UC-16)

#### UC-0 — User Registration
- **Requirement:** Must be a spot for registering a new account.
- **User Story:** Customers must be able to create a customer account.

![UC-0 Diagram](docs/images/use-case-diagrams/uc-0.png)

#### UC-1 — User Login
- **Requirement:** Must be a spot for logging in.
- **User Story:** Customers, admins, and hairdressers must be able to log in.

![UC-1 Diagram](docs/images/use-case-diagrams/uc-1.png)

#### UC-2 — Select Preferred Authentication Method
- **Requirement:** Must be able to select a preferred authentication method between (phone, auth app, or email).
- **User Story:** Customers, admins, and hairdressers must select and set up their preferred authentication method.

![UC-2 Diagram](docs/images/use-case-diagrams/uc-2.png)

#### UC-3 — Authenticate Using Preferred Method
- **Requirement:** Must be able to authenticate using their preferred method.
- **User Story:** Customers, admins, and hairdressers must authenticate after logging in with their preferred method.

![UC-3 Diagram](docs/images/use-case-diagrams/uc-3.png)

#### UC-4 — Make an Appointment
- **Requirement:** Must be able to make an appointment.
- **User Story:** Customers, hairdressers, and admins must be able to set an appointment.

![UC-4 Diagram](docs/images/use-case-diagrams/uc-4.png)

#### UC-5 — See Hairdresser Availability
- **Requirement:** Must be able to see which hairdressers are available.
- **User Story:** Customers, hairdressers, and admins must be able to see which hairdressers are available.

![UC-5 Diagram](docs/images/use-case-diagrams/uc-5.png)

#### UC-6 — Cancel Appointment
- **Requirement:** Must be able to cancel an appointment.
- **User Story:** Customers, hairdressers, and admins must be able to cancel an appointment.

![UC-6 Diagram](docs/images/use-case-diagrams/uc-6.png)

#### UC-7 — Change Availability
- **Requirement:** Must be able to change availability.
- **User Story:** Admins and hairdressers must be able to change their availability.

![UC-7 Diagram](docs/images/use-case-diagrams/uc-7.png)

#### UC-8 — Access User Information
- **Requirement:** Must be able to access user information.
- **User Story:** Admins and customers must be able to access user information.

![UC-8 Diagram](docs/images/use-case-diagrams/uc-8.png)

#### UC-9 — Change Password
- **Requirement:** Must be able to change their own password.
- **User Story:** Admins, customers, and hairdressers must be able to log in and change their password.

![UC-9 Diagram](docs/images/use-case-diagrams/uc-9.png)

#### UC-10 — Booking Confirmation Message
- **Requirement:** Must show booking confirmation message with name, date, and hairdresser.
- **User Story:** Customers must be given a confirmation message that shows their name, the date/time of the appointment, and the hairdresser working with them.

![UC-10 Diagram](docs/images/use-case-diagrams/uc-10.png)

#### UC-11 — Incorrect Login Password Error
- **Requirement:** Must display an error message if the password is not right when logging in.
- **User Story:** Customers, admins, and hairdressers must be shown an error message if an incorrect username or password is entered.

![UC-11 Diagram](docs/images/use-case-diagrams/uc-11.png)

#### UC-12 — Account Creation Password Mismatch Error
- **Requirement:** Must display an error message if passwords do not match when creating an account.
- **User Story:** Customers, admins, and hairdressers must be shown an error message if passwords do not match when creating their account.

![UC-12 Diagram](docs/images/use-case-diagrams/uc-12.png)

#### UC-13 — Create / Delete Hairdresser Accounts
- **Requirement:** Must be able to create / delete hairdresser accounts.
- **User Story:** Admins must have access to create and delete hairdresser accounts.

![UC-13 Diagram](docs/images/use-case-diagrams/uc-13.png)

#### UC-14 — View List of Services
- **Requirement:** Must be able to view a list of services.
- **User Story:** Customers, hairdressers, and admins must be able to view a list of services.
- **Diagram:** _See Figma board in `UC-14.doc` (export PNG to `docs/images/use-case-diagrams/uc-14.png`)._

#### UC-15 — Running Total of Reward Points
- **Requirement:** Must be a running total of reward points.
- **User Story:** Admins and customers must be able to see the amount of reward points for each customer.
- **Diagram:** _See Figma board in `UC-15.doc` (export PNG to `docs/images/use-case-diagrams/uc-15.png`)._

#### UC-16 — Relational Database Storage
- **Requirement:** Must be a database for storing all relational information.
- **User Story:** Admins must be able to make SQL inquiries, updates, and insertions.
- **Diagram:** _See Figma board in `UC-16.doc` (export PNG to `docs/images/use-case-diagrams/uc-16.png`)._

## 4: Detailed Requirements

### a. CRC Cards



### b. UML Class Diagrams

_To be added._

### c. GUI Mock-Ups

_To be added._

### d. Data-Flow Diagrams (DFD)

_To be added._

## 5: Code Documentation

- **Javadoc HTML Documentation:** [`CodeDocumentation/docs/index.html`](CodeDocumentation/docs/index.html)

## 6: Testing Documentation
| Requirement            | Person  | Coding Completed? | Testing Added? | Testing Passed? |
|------------------------|---------|:-----------------:|:--------------:|:---------------:|
| User Services          | Eden    | Completed         | Yes            | Yes             |
| Appointment Service    | Eden    | Completed         | Yes            | Yes             |
| User Controller        | Ruddy   | Completed         | Yes            | Yes             |
| Appointment Controller | Ruddy   | Completed         | Yes            | Yes             |
| User                   | Michael | Completed         | Yes            | Yes             |
| Stylist                | Michael | Completed         | Yes            | Yes             |
| Admin                  | Jake    | Completed         | Yes            | Yes             |
| Appointment            | Julie   | Completed         | Yes            | Yes             |
| Customer               | Julie   | Completed         | Yes            | Yes             |

## Testing Results

### Test 1
![Test 1 Results](TESTING%20IMAGES/Test1.png)

### Test 2
![Test 2 Results](TESTING%20IMAGES/Test2.png)

### Test 3
![Test 3 Results](TESTING%20IMAGES/Test3.png)
