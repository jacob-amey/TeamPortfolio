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

#### User (Abstract Class)

| Field | Details |
|---|---|
| **Class** | User (abstract base class) |
| **Purpose** | Represents a system account and centralizes shared identity, contact, authentication, and authorization behavior for all user roles. |
| **Key Attributes** | • User ID <br> • Username <br> • Encrypted password <br> • Role <br> • First name and last name <br> • Email address and phone number <br> • Account status |
| **Responsibilities** | • Store account identity, credentials, contact details, role, and account status. <br> • Authenticate login credentials through the authentication collaborator. <br> • Support password changes and account status checks. <br> • Provide common role-based access information to subclasses. |
| **Collaborators** | • Authentication <br> • Menu <br> • Admin, Stylist, and Customer subclasses |

---

#### Admin

| Field | Details |
|---|---|
| **Class** | Admin (subclass of User) |
| **Purpose** | Represents an authorized administrator who manages salon users, schedules, services, and appointments across the system. |
| **Key Attributes** | • Administrator ID <br> • Privilege level <br> • System permissions |
| **Responsibilities** | • Create and delete stylist accounts. <br> • Search and view user profiles and appointment records. <br> • Book or cancel appointments for customers when authorized. <br> • Edit stylist schedules and service menu details. <br> • Apply elevated permissions while following role-based access rules. |
| **Collaborators** | • Schedule <br> • Appointment <br> • Service <br> • Customer <br> • Stylist <br> • Menu |

---

#### Stylist

| Field | Details |
|---|---|
| **Class** | Stylist (subclass of User) |
| **Purpose** | Represents a hairdresser who provides salon services, manages availability, and interacts with assigned appointments. |
| **Key Attributes** | • Hairdresser ID <br> • Service specialties <br> • Active status <br> • Working hours and shifts <br> • Unavailable time blocks |
| **Responsibilities** | • View daily appointment lists and past or future schedule calendars. <br> • Calculate appointment totals for the current month or pay period. <br> • Update working hours, shifts, and unavailable time-off blocks. <br> • Book or cancel appointments on behalf of eligible customers. <br> • Mark appointments as completed. |
| **Collaborators** | • Schedule <br> • Appointment <br> • Service <br> • Customer <br> • Admin |

---

#### Customer

| Field | Details |
|---|---|
| **Class** | Customer (subclass of User) |
| **Purpose** | Represents a salon client who browses services, views stylist availability, and manages personal appointment bookings. |
| **Key Attributes** | • Customer profile details <br> • Appointment history <br> • Upcoming appointments <br> • Contact information inherited from User |
| **Responsibilities** | • Register a new customer profile account. <br> • Track past and upcoming appointment history. <br> • Browse available salon services and durations. <br> • View stylist availability without seeing other clients' private details. <br> • Book new appointments and cancel upcoming appointments. |
| **Collaborators** | • Appointment <br> • Service <br> • Schedule <br> • Stylist |

---

#### Appointment

| Field | Details |
|---|---|
| **Class** | Appointment |
| **Purpose** | Represents a scheduled salon booking connecting one customer, one stylist, one service, and a reserved time slot. |
| **Key Attributes** | • Appointment ID <br> • Customer <br> • Stylist <br> • Selected service <br> • Date and time <br> • Status <br> • Confirmation details |
| **Responsibilities** | • Create a booking when a customer selects an available service and stylist time slot. <br> • Store appointment details and current status. <br> • Cancel or update appointment status. <br> • Generate booking confirmation messages with customer name, date, and stylist. <br> • Prevent scheduling conflicts by checking availability before reserving a slot. |
| **Collaborators** | • Customer <br> • Stylist <br> • Schedule <br> • Service <br> • Menu <br> • Admin |

---

#### Schedule

| Field | Details |
|---|---|
| **Class** | Schedule |
| **Purpose** | Represents stylist availability and reserved appointment time slots used to determine when services can be booked. |
| **Key Attributes** | • Stylist availability <br> • Working hours <br> • Shifts <br> • Unavailable time blocks <br> • Reserved appointment slots |
| **Responsibilities** | • Store working hours, shifts, and unavailable time blocks. <br> • Display available stylists for a requested service and time. <br> • Reserve slots when appointments are booked. <br> • Release slots when appointments are canceled. <br> • Detect and prevent overlapping appointments. <br> • Allow authorized users to change availability. |
| **Collaborators** | • Stylist <br> • Appointment <br> • Customer <br> • Admin <br> • Service |

---

#### Service

| Field | Details |
|---|---|
| **Class** | Service |
| **Purpose** | Represents a salon offering that can be displayed, priced, described, selected, and scheduled. |
| **Key Attributes** | • Service ID <br> • Name <br> • Description <br> • Duration <br> • Price <br> • Availability status |
| **Responsibilities** | • Display service names, descriptions, prices, and durations. <br> • Indicate whether a service is currently available. <br> • Support customer service selection during booking. <br> • Provide required duration and service details to Appointment and Schedule. <br> • Allow authorized administrators to update service information through the menu. |
| **Collaborators** | • Menu <br> • Appointment <br> • Schedule <br> • Customer <br> • Stylist <br> • Admin |

---

#### Authentication (Abstract Class)

| Field | Details |
|---|---|
| **Class** | Authentication (abstract base class) |
| **Purpose** | Defines shared login and two-factor authentication behavior for supported sign-in methods. |
| **Key Attributes** | • Login identifier <br> • Password verification result <br> • Two-factor authentication method <br> • Login session state <br> • Failed attempt count |
| **Responsibilities** | • Verify login credentials. <br> • Validate user identity. <br> • Generate and verify two-factor authentication codes. <br> • Send two-factor authentication codes to the preferred contact method. <br> • Manage user login sessions. <br> • Handle failed two-factor authentication attempts. |
| **Collaborators** | • User <br> • EmailLogIn <br> • PhoneLogIn |

---

#### EmailLogIn

| Field | Details |
|---|---|
| **Class** | EmailLogIn (extends Authentication) |
| **Purpose** | Authenticates a user using an email address, password, and two-factor authentication workflow. |
| **Key Attributes** | • Email address <br> • Password <br> • Two-factor authentication request <br> • Login success or failure state |
| **Responsibilities** | • Allow a user to log in with email and password. <br> • Validate email format. <br> • Look up the account associated with the email address. <br> • Request two-factor authentication. <br> • Handle incorrect email, passwo |
| **Collaborators** | Not specified in original CRC card. |

---

#### PhoneLogIn

| Field | Details |
|---|---|
| **Class** | PhoneLogIn (extends Authentication) |
| **Purpose** | Authenticates a user using a phone number, password, verification code, and phone-based two-factor authentication workflow. |
| **Key Attributes** | • Phone number <br> • Password <br> • Text-message verification code <br> • Preferred phone-based authentication option <br> • Login success or failure state |
| **Responsibilities** | • Authenticate users with a phone number and password or verification code. <br> • Send verification or two-factor codes by text message. <br> • Validate phone-number credentials before login. <br> • Display an error message when credentials or verification codes are incorrect. <br> • Support the user's preferred phone-based authentication option. |
| **Collaborators** | • Authentication <br> • User <br> • Customer <br> • Admin <br> • Stylist <br> • Menu |

---

#### Menu

| Field | Details |
|---|---|
| **Class** | Menu |
| **Purpose** | Provides role-based navigation and access to authentication options, user information, password changes, services, and appointment booking functions. |
| **Key Attributes** | • Available navigation options <br> • Logged-in user role <br> • Preferred authentication method selection <br> • Service list display state <br> • Selected service option |
| **Responsibilities** | • Display navigation options based on the logged-in user's role. <br> • Let users select a preferred authentication method. <br> • Provide access to user information and password-change functions. <br> • Display all services, available services, prices, and descriptions. <br> • Allow customers to select a service and begin appointment booking. <br> • Allow admins to edit or update the service menu. |
| **Collaborators** | • User <br> • Authentication <br> • EmailLogIn <br> • PhoneLogIn <br> • Customer <br> • Admin <br> • Service <br> • Appointment <br> • Schedule |
### b. UML Class Diagrams

_To be added._

### c. GUI Mock-Ups

_To be added._

### d. Data-Flow Diagrams (DFD)

![Full Data Flow Diagram](docs/images/dfd/full-data-flow-diagram.png)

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
