<div align="center">

# Team JERM | Hair Salon Portfolio

**CSC-427 – Software Engineering · Fall 2026**  
**Project:** SalonApp — Hair Salon Management Application  
**Team:** JERM  
**Authors:** Jacob Amey · Julie Ray · Eden Nozier · Ruddy Araujo Ramirez · Michael Ferraro

</div>

## What our team delivered

This portfolio documents a five-person software engineering project. Our Java console prototype supports user management and appointment creation, lookup, changes and cancellation. The proposed GUI, two-factor login, loyalty program and relational database belong to the design scope.

**Jacob Amey’s contributions** include the [registration use case](https://github.com/jacob-amey/TeamPortfolio/commit/f4616fd), [data-flow documentation](https://github.com/jacob-amey/TeamPortfolio/commit/730c95d) and [test plan and coverage write-up](https://github.com/jacob-amey/TeamPortfolio/commit/2c57bf9).

Follow an appointment from the [proposed booking flow](docs/images/dfd/booking-data-flow-diagram.png) to the [implemented service API](CodeDocumentation/docs/edu/secourse/salonapp/services/AppointmentService.html) and [test results](#testing-results). The application source is private.

## Table of Contents

- [2: Description / Metaphor](#2-description--metaphor)
  - [Project Description](#project-description)
  - [System Metaphor](#system-metaphor)
- [3: High-Level Requirements](#3-high-level-requirements)
  - [User Stories](#user-stories)
  - [Use Cases](#use-cases)
  - [Use Case Diagrams (UC-0 – UC-16)](#use-case-diagrams-uc-0--uc-16)
- [4: Proposed design and detailed requirements](#4-proposed-design-and-detailed-requirements)
  - [a. CRC Cards](#a-crc-cards)
  - [b. UML Class Diagrams](#b-uml-class-diagrams)
  - [c. GUI Mock-Ups](#c-gui-mock-ups)
  - [d. Data-Flow Diagrams (DFD)](#d-data-flow-diagrams-dfd)
- [5: Code Documentation](#5-code-documentation)
  - [Viewing the JavaDoc](#viewing-the-javadoc)
  - [Package & Class Overview](#package--class-overview)
  - [API Reference](#api-reference)
- [6: Testing Documentation](#6-testing-documentation)
  - [Development & Testing Status](#development--testing-status)
  - [Test Plan](#test-plan)
  - [Testing Results](#testing-results)
  - [JaCoCo Code Coverage](#jacoco-code-coverage)

## 2: Description / Metaphor

### Project Description
The target design would support the following salon workflows.

- **Customers** could browse services, check availability, book or cancel appointments and track loyalty points.
- **Stylists** could manage shifts, update time off and review upcoming appointments.
- **Administrators** could manage staff accounts, resolve scheduling conflicts and maintain user records in a relational database.

### System Metaphor

The proposed interface would combine a **digital salon front desk and master appointment book**. Customers would see a service menu and loyalty card, stylists would have a station schedule and administrators would oversee the master ledger.

## 3: High-Level Requirements

### User Stories

| Use Case | Requirement | User Story | Roles |
| :---: | :--- | :--- | :--- |
| **UC-0** | Must provide a spot for registering a new account. | Customers must be able to create a customer account. | Customer |
| **UC-1** | Must provide a spot for logging in. | Customers, admins, and hairdressers must be able to log in. | Customer, Hairdresser, Admin |
| **UC-2** | Must allow selecting a preferred authentication method (phone, auth app, or email). | Customers, admins, and hairdressers must select and set up their preferred authentication method. | Customer, Hairdresser, Admin |
| **UC-3** | Must allow authenticating using the preferred method. | Customers, admins, and hairdressers must authenticate after logging in with their preferred method. | Customer, Hairdresser, Admin |
| **UC-4** | Must allow making an appointment. | Customers, hairdressers, and admins must be able to set an appointment. | Customer, Hairdresser, Admin |
| **UC-5** | Must show which hairdressers are available. | Customers, hairdressers, and admins must be able to see which hairdressers are available. | Customer, Hairdresser, Admin |
| **UC-6** | Must allow canceling an appointment. | Customers, hairdressers, and admins must be able to cancel an appointment. | Customer, Hairdresser, Admin |
| **UC-7** | Must allow changing availability. | Admins and hairdressers must be able to change their availability. | Hairdresser, Admin |
| **UC-8** | Must allow accessing user information. | Customers can view their own profiles, and administrators can view authorized user records. | Customer, Admin |
| **UC-9** | Must allow changing one's own password. | Admins, customers, and hairdressers must be able to log in and change their password. | Customer, Hairdresser, Admin |
| **UC-10** | Must show a booking confirmation message with name, date, and hairdresser. | Customers must receive a confirmation message showing their name, appointment date/time, and assigned hairdresser. | Customer |
| **UC-11** | Must display an error message if the login password is incorrect. | Customers, admins, and hairdressers must see an error message if an incorrect username or password is entered. | Customer, Hairdresser, Admin |
| **UC-12** | Must display an error message if passwords do not match during account creation. | Customers, admins, and hairdressers must see an error message if passwords do not match when creating an account. | Customer, Hairdresser, Admin |
| **UC-13** | Must allow creating and deleting hairdresser accounts. | Admins must have access to create and delete hairdresser accounts. | Admin |
| **UC-14** | Must allow viewing a list of services. | Customers, hairdressers, and admins must be able to view a list of services. | Customer, Hairdresser, Admin |
| **UC-15** | Must maintain a running total of reward points. | Admins and customers must be able to see the reward points total for each customer. | Customer, Admin |
| **UC-16** | Must provide a database for storing all relational information. | Admins can use SQL queries, updates, and inserts to manage stored records. | Admin |

### Use Cases

Expand any category below to view the full use case specifications (description, preconditions, workflow, results, alternates, and entities involved).

<details>
<summary><strong>Account &amp; Authentication Use Cases (UC-0 – UC-3, UC-9, UC-11, UC-12)</strong></summary>

#### UC-0 — Customer Registration
- **Description:** A prospective customer creates an account so they can sign in and book appointments.
- **Preconditions:** The customer can access the registration page and has a valid email address.
- **Workflow:**
  1. Open the registration page from the sign-in screen.
  2. Enter a first name, last name, username, email, password, and password confirmation.
  3. Select **Create Account** and review the information.
  4. Accept the terms and confirm registration.
  5. The system creates the account, displays a confirmation, and sends a confirmation email.
- **Results:** The customer account is created and the customer can proceed to sign in. UC-2 describes how to set up the preferred two-factor authentication method.
- **Alternates:** If a required field is empty, the passwords differ, or the username or email is already registered, the system displays an error and lets the customer correct the form.
- **Entities Involved:** Prospective customer, registration form, customer account, confirmation email.

#### UC-1 — User Login
- **Description:** Customers, admins, and hairdressers log into their accounts.
- **Preconditions:** User has an existing account and enters valid credentials.
- **Workflow:**
  1. User navigates to the login page.
  2. User enters username and password and clicks **Login**.
  3. User authenticates using their configured secondary authentication method.

#### UC-2 — Select Preferred Authentication Method
- **Description:** Customers, admins, and hairdressers select and set up their preferred 2FA method.
- **Preconditions:** Account exists, user is logged in with username/password, and user has a device or account for secondary authentication.
- **Workflow:**
  1. After creating an account, user is prompted to choose phone, authentication app, or email.
  2. User enters the contact/setup details for the chosen method.
  3. System sends a verification code; user enters the code or approves the prompt.
  4. System verifies and saves the authentication method.

#### UC-3 — Authenticate Using Preferred Method
- **Description:** Customers, admins, and hairdressers complete 2FA verification after entering login credentials.
- **Preconditions:** Account exists with a configured 2FA method and user has entered valid username/password.
- **Workflow:**
  1. User logs into an existing account.
  2. System sends a verification code via the user's preferred method.
  3. User enters the verification code in the login portal.
  4. System validates the code and grants access.

#### UC-9 — Change Password
- **Description:** Allows any authenticated user to update their current password to a new, secure password.
- **Preconditions:** User is logged in and authenticated.
- **Workflow:**
  1. User navigates to **Account Settings → Security & Password**.
  2. User enters Current Password, New Password, and Confirm New Password, then clicks **Save Password**.
  3. System verifies the current password, checks complexity rules (8+ chars, uppercase, lowercase, number, special char), and verifies the new passwords match.
  4. System securely hashes and stores the new password, displays a success banner, and emails a confirmation alert.
- **Alternates:** Incorrect current password, failed complexity validation, or mismatched confirmation fields display inline errors without updating the password.
- **Entities Involved:** Customer, Hairdresser, Administrator.

#### UC-11 — Incorrect Login Password Error
- **Description:** Displays an error message if an Admin, Hairdresser, or Customer enters an incorrect password at login.
- **Preconditions:** User enters an incorrect password.
- **Workflow:**
  1. User enters email/username and password on the login screen.
  2. Credentials check fails.
  3. System displays `"Either username or password is wrong, please enter it again"` along with remaining login attempts before reset is required.
- **Alternates:** If unable to reset their own password, the user contacts an administrator.
- **Entities Involved:** User, Logging Service, Admin.

#### UC-12 — Account Creation Password Mismatch Error
- **Description:** Notifies the user when the password and confirm-password fields do not match during account creation.
- **Preconditions:** User or Admin is creating an account and enters two differing passwords.
- **Workflow:**
  1. User or Admin fills out the registration form, password box, and confirm-password box.
  2. System compares both fields, detects a mismatch, and displays a mismatch notification.
- **Entities Involved:** User, Admin, System.

</details>

<details>
<summary><strong>Appointments &amp; Scheduling Use Cases (UC-4 – UC-7, UC-10)</strong></summary>

#### UC-4 — Make an Appointment
- **Description:** A client books an appointment for themselves, or a hairdresser/admin books on a client's behalf. The system checks availability, saves the booking, and sends confirmation.
- **Preconditions:** Actor has an active account; target client has a profile; hairdresser hours and services are configured; actor is authorized.
- **Workflow:**
  1. Actor logs in; system identifies role.
  2. Actor selects **Make an Appointment** (hairdresser/admin chooses target client).
  3. Actor chooses service, hairdresser, and date; system shows available slots.
  4. Actor selects a time, reviews appointment details, and confirms booking.
  5. System rechecks availability, saves the appointment, reserves the time slot, and sends confirmation/notifications.
- **Alternates:** Invalid login, unauthorized/missing client profile, missing fields, no available times, unconfirmed booking, race-condition slot conflict, save failure, or notification delivery failure.
- **Entities Involved:** Client, Hairdresser, Admin.

#### UC-5 — See Hairdresser Availability
- **Description:** Clients view available appointment times; hairdressers view their own schedule; admins view schedules for any or all hairdressers.
- **Preconditions:** Actor has an active account; hairdresser profile, working hours, existing appointments, and unavailable blocks exist.
- **Workflow:**
  1. Actor logs in and selects **View Availability / View Schedule**.
  2. Client chooses a hairdresser, hairdresser views own schedule, or admin selects any/all staff.
  3. Actor picks a date or daily/weekly/monthly view.
  4. System displays working hours and available slots (hiding private client details from other clients).
- **Alternates:** Invalid login, missing hairdresser, unauthorized schedule access, invalid date range, retrieval error, or no available slots.
- **Entities Involved:** Client, Hairdresser, Admin.

#### UC-6 — Cancel Appointment
- **Description:** A client cancels their own upcoming appointment, a hairdresser cancels an assigned appointment, or an admin cancels any upcoming appointment.
- **Preconditions:** Actor has an active authorized account; appointment is scheduled in the future and not already canceled or completed.
- **Workflow:**
  1. Actor logs in and views manageable upcoming appointments.
  2. Actor selects an appointment, clicks **Cancel Appointment**, and confirms.
  3. System verifies status/permissions, marks appointment canceled, releases the hairdresser's time slot, retains the record for reference, and sends cancellation notifications.
- **Alternates:** Invalid login, no upcoming appointments, cancellation declined, already canceled/completed, permission revoked, save failure, or notification failure.
- **Entities Involved:** Client, Hairdresser, Admin.

#### UC-7 — Change Availability
- **Description:** Hairdressers update their working hours, shifts, and unavailable blocks; admins adjust availability for any hairdresser.
- **Preconditions:** Hairdresser or Admin is authenticated and target hairdresser account is active.
- **Workflow:**
  1. Actor opens **Schedule Management / Availability** (admin picks hairdresser from staff list).
  2. Actor selects a date or recurring weekly timeframe and updates shifts/time-off blocks.
  3. System checks for conflicts with confirmed customer appointments, saves changes, and confirms `"Availability successfully updated."`
- **Alternates:** Existing appointment conflicts prompt actor to reschedule/cancel affected bookings or discard changes; invalid time ranges (end before start) are blocked inline.
- **Entities Involved:** Hairdresser, Administrator.

#### UC-10 — Booking Confirmation Message
- **Description:** Customer receives a confirmation message containing their name, appointment date/time, and assigned hairdresser.
- **Preconditions:** User has a valid account and booked an available service and time slot.
- **Workflow:**
  1. User completes an appointment booking.
  2. System emails confirmation with full appointment details.
- **Alternates:** If not received, user can verify the booking in their Appointments section.
- **Entities Involved:** User, User Appointments, Available Times, Confirmation Message.

</details>

<details>
<summary><strong>Profiles, Staff, Services, Rewards &amp; Database Use Cases (UC-8, UC-13 – UC-16)</strong></summary>

#### UC-8 — Access User Information
- **Description:** Customers view their own profile, booking history, and reward points; admins search and inspect all registered user records.
- **Preconditions:** Actor is authenticated and RBAC is enforced.
- **Workflow:**
  - *Path A (Customer):* Selects **My Profile / Account Details** → system displays contact details, 2FA method, reward points, and appointment history.
  - *Path B (Admin):* Opens **User Management / Directory**, filters by role/status/name/email, and inspects full user files.
- **Alternates:** No matching user record found, or expired session/unauthorized profile access redirects to login.
- **Entities Involved:** Customer, Administrator.

#### UC-13.1 — Create Hairdresser Account
- **Description:** Admin creates an account for a new hairdresser.
- **Preconditions:** Actor is logged in as Admin with the hairdresser's required details.
- **Workflow:** Admin navigates to the Hairdresser section, clicks **Create**, enters staff details, generates a temporary password, and sends credentials to the hairdresser.
- **Alternates:** If direct creation fails, generates a temporary registration link.
- **Entities Involved:** Hairdresser, Admin.

#### UC-13.2 — Delete Hairdresser Account
- **Description:** Admin deletes an inactive hairdresser account.
- **Preconditions:** Logged in as Admin; hairdresser has no assigned appointments and has been inactive for at least 2 weeks.
- **Workflow:** Admin opens Hairdresser section, locates target account, clicks **Delete**, confirms warning checkbox, and submits.
- **Alternates:** If account is not found, admin checks the deleted-accounts log.
- **Entities Involved:** Admin, Hairdresser.

#### UC-14 — View List of Services
- **Description:** Customers, hairdressers, and admins view the catalog of available salon services.
- **Preconditions:** User is logged into the application.
- **Workflow:** User logs in, navigates to available hairdressers/services, and views the service list.
- **Alternates:** If no hairdressers are available, services are still displayed in read-only mode.
- **Entities Involved:** Admin, User, Hairdresser, Availability Calendar.

#### UC-15 — Running Total of Reward Points
- **Description:** Tracks cumulative reward points earned by each customer for completed eligible services.
- **Preconditions:** Valid customer or admin account logged in; customer record exists with a reward points field.
- **Workflow:**
  1. Customer (or Admin) logs in with 2FA and opens **Reward Points**.
  2. System retrieves and displays the customer's current point balance.
  3. Upon completion of an eligible service, system adds earned points, validates, and saves the updated total.
- **Alternates:** Login/2FA failure, missing customer record, zero balance displays `0`, ineligible services leave total unchanged.
- **Entities Involved:** Customer, Customer Record, Reward Points, Services.

#### UC-16 — Administrator Database Management
- **Description:** Allows administrators to retrieve, insert, and update records in the hair salon database using SQL queries.
- **Preconditions:** Authenticated Admin with database privileges and an active database connection.
- **Workflow:**
  1. Admin logs in with 2FA and opens the database management console.
  2. Admin enters an SQL query, update, or insert command.
  3. System validates the SQL, executes it against the database, saves changes, and displays the results/confirmation.
- **Alternates:** Invalid login/2FA, insufficient privileges, SQL syntax error, missing record/fields, or database unavailability.
- **Entities Involved:** Administrator, Hair Salon Database, Customer/Appointment/Service/Reward Points Records.

</details>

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

![UC-14 Diagram](docs/images/use-case-diagrams/uc-14.png)

#### UC-15 — Running Total of Reward Points
- **Requirement:** Must be a running total of reward points.
- **User Story:** Admins and customers must be able to see the amount of reward points for each customer.

![UC-15 Diagram](docs/images/use-case-diagrams/uc-15.png)

#### UC-16 — Relational Database Storage
- **Requirement:** Must be a database for storing all relational information.
- **User Story:** Admins must be able to make SQL inquiries, updates, and insertions.

![UC-16 Diagram](docs/images/use-case-diagrams/uc-16.png)

## 4: Proposed design and detailed requirements

### a. CRC Cards

The object-oriented domain design is built around **11 core classes** spanning users, scheduling, services, authentication, and navigation.

| Class | Type | Primary Purpose | Key Collaborators |
| :--- | :--- | :--- | :--- |
| **`User`** | Abstract Base | Centralizes shared identity, contact, authentication, and authorization behavior for all roles. | `Authentication`, `Menu`, `Admin`, `Stylist`, `Customer` |
| **`Admin`** | Subclass of `User` | Manages salon users, schedules, services, and appointments with elevated permissions. | `Schedule`, `Appointment`, `Service`, `Customer`, `Stylist`, `Menu` |
| **`Stylist`** | Subclass of `User` | Represents a hairdresser who delivers services, manages availability, and views assigned bookings. | `Schedule`, `Appointment`, `Service`, `Customer`, `Admin` |
| **`Customer`** | Subclass of `User` | Represents a salon client who browses services, checks availability, and manages personal bookings. | `Appointment`, `Service`, `Schedule`, `Stylist` |
| **`Appointment`** | Concrete | Connects one customer, one stylist, one service, and a reserved time slot. | `Customer`, `Stylist`, `Schedule`, `Service`, `Menu`, `Admin` |
| **`Schedule`** | Concrete | Tracks stylist working hours, shifts, unavailable blocks, and reserved slots to prevent overlaps. | `Stylist`, `Appointment`, `Customer`, `Admin`, `Service` |
| **`Service`** | Concrete | Defines salon offerings (name, description, duration, price, availability status). | `Menu`, `Appointment`, `Schedule`, `Customer`, `Stylist`, `Admin` |
| **`Authentication`** | Abstract Base | Defines shared login verification, 2FA code generation/validation, and session state. | `User`, `EmailLogIn`, `PhoneLogIn` |
| **`EmailLogIn`** | Subclass of `Authentication` | Authenticates users via email address, password, and 2FA workflow. | `Authentication`, `User`, `Menu` |
| **`PhoneLogIn`** | Subclass of `Authentication` | Authenticates users via phone number, password/SMS code, and phone-based 2FA. | `Authentication`, `User`, `Customer`, `Admin`, `Stylist`, `Menu` |
| **`Menu`** | Concrete | Provides role-based navigation for auth settings, profiles, password changes, services, and bookings. | `User`, `Authentication`, `EmailLogIn`, `PhoneLogIn`, `Customer`, `Admin`, `Service`, `Appointment`, `Schedule` |

<details>
<summary><strong>Expand Full CRC Card Specifications (Attributes, Responsibilities &amp; Collaborators)</strong></summary>

#### `User` *(Abstract Base Class)*
- **Key Attributes:** User ID, Username, Encrypted password, Role, First & last name, Email address & phone number, Account status.
- **Responsibilities:** Store account identity, credentials, contact details, role, and status; authenticate login credentials through `Authentication`; support password changes and status checks; provide role-based access info to subclasses.
- **Collaborators:** `Authentication`, `Menu`, `Admin`, `Stylist`, `Customer`.

#### `Admin` *(extends `User`)*
- **Key Attributes:** Administrator ID, Privilege level, System permissions.
- **Responsibilities:** Create and delete stylist accounts; search and view user profiles and appointment records; book or cancel appointments for customers when authorized; edit stylist schedules and service menu details; enforce role-based access rules.
- **Collaborators:** `Schedule`, `Appointment`, `Service`, `Customer`, `Stylist`, `Menu`.

#### `Stylist` *(extends `User`)*
- **Key Attributes:** Hairdresser ID, Service specialties, Active status, Working hours and shifts, Unavailable time blocks.
- **Responsibilities:** View daily appointment lists and past/future calendars; calculate appointment totals for the current month or pay period; update working hours, shifts, and time-off blocks; book or cancel appointments for eligible customers; mark appointments completed.
- **Collaborators:** `Schedule`, `Appointment`, `Service`, `Customer`, `Admin`.

#### `Customer` *(extends `User`)*
- **Key Attributes:** Customer profile details, Appointment history, Upcoming appointments, Contact info inherited from `User`.
- **Responsibilities:** Register a new customer account; track past and upcoming appointment history; browse available salon services and durations; view stylist availability without exposing other clients' private details; book and cancel personal appointments.
- **Collaborators:** `Appointment`, `Service`, `Schedule`, `Stylist`.

#### `Appointment`
- **Key Attributes:** Appointment ID, Customer, Stylist, Selected service, Date and time, Status, Confirmation details.
- **Responsibilities:** Create bookings when a customer selects an available service and stylist slot; store appointment details and status; cancel or update status; generate booking confirmation messages (customer name, date, stylist); prevent scheduling conflicts.
- **Collaborators:** `Customer`, `Stylist`, `Schedule`, `Service`, `Menu`, `Admin`.

#### `Schedule`
- **Key Attributes:** Stylist availability, Working hours, Shifts, Unavailable time blocks, Reserved appointment slots.
- **Responsibilities:** Store working hours, shifts, and unavailable blocks; display available stylists for a requested service/time; reserve and release slots on booking/cancellation; detect overlapping appointments; allow authorized availability updates.
- **Collaborators:** `Stylist`, `Appointment`, `Customer`, `Admin`, `Service`.

#### `Service`
- **Key Attributes:** Service ID, Name, Description, Duration, Price, Availability status.
- **Responsibilities:** Display service names, descriptions, prices, and durations; indicate availability; support customer selection during booking; provide duration details to `Appointment` and `Schedule`; allow admins to update service offerings.
- **Collaborators:** `Menu`, `Appointment`, `Schedule`, `Customer`, `Stylist`, `Admin`.

#### `Authentication` *(Abstract Base Class)*
- **Key Attributes:** Login identifier, Password verification result, Two-factor authentication method, Login session state, Failed attempt count.
- **Responsibilities:** Verify login credentials; validate user identity; generate, send, and verify 2FA codes via preferred contact method; manage login sessions; handle failed 2FA attempts.
- **Collaborators:** `User`, `EmailLogIn`, `PhoneLogIn`.

#### `EmailLogIn` *(extends `Authentication`)*
- **Key Attributes:** Email address, Password, Two-factor authentication request, Login success or failure state.
- **Responsibilities:** Authenticate users with email and password; validate email format; look up accounts by email; request 2FA; handle invalid email, password, or verification errors.
- **Collaborators:** `Authentication`, `User`, `Menu`.

#### `PhoneLogIn` *(extends `Authentication`)*
- **Key Attributes:** Phone number, Password, Text-message verification code, Preferred phone-based auth option, Login success or failure state.
- **Responsibilities:** Authenticate users with phone number and password/verification code; send SMS verification/2FA codes; validate phone credentials; display errors on invalid credentials or codes.
- **Collaborators:** `Authentication`, `User`, `Customer`, `Admin`, `Stylist`, `Menu`.

#### `Menu`
- **Key Attributes:** Available navigation options, Logged-in user role, Preferred auth method selection, Service list display state, Selected service option.
- **Responsibilities:** Display role-based navigation options; allow selecting preferred 2FA method; provide access to profiles and password changes; display services, prices, and descriptions; launch appointment booking; allow admins to edit the service menu.
- **Collaborators:** `User`, `Authentication`, `EmailLogIn`, `PhoneLogIn`, `Customer`, `Admin`, `Service`, `Appointment`, `Schedule`.

</details>

### b. UML Class Diagrams

The UML class diagram illustrates inheritance hierarchies (`User` → `Customer`, `Admin`, `Stylist`; `Authentication` → `PhoneLogIn`, `EmailLogIn`), attributes, methods, and associations across the SalonApp architecture.

- **Vector PDF:** [Download Full-Resolution UML Class Diagram (PDF)](docs/images/uml/uml-class-diagram.pdf)

![UML Class Diagram](docs/images/uml/uml-class-diagram.png)

### c. GUI Mock-Ups

Interactive UI wireframes, screen flows, and layout mock-ups for SalonApp are maintained on our shared Figma board:

- **Figma Board:** [Hair Salon Markup — Interactive GUI Mock-Ups](https://www.figma.com/board/FHV14POIw4K3nJVXJEwhYj/Hair-Salon-Markup?node-id=0-1&t=MiLhVTaoQgs5J8wM-0)

#### Graphic User Interface — Smaller Screen
![Graphic User Interface Smaller Screen](GUI/GUI.jpeg)

#### Graphic User Interface — Bigger Screen
![Graphic User Interface Bigger Screen](GUI/GUIBigger.jpeg)

Planned screens and user flows include:
- **Authentication & Onboarding:** Login portal, New Customer Registration, Password Mismatch / Login Error alerts, and 2FA Method Selection & Verification.
- **Customer Views:** Service Catalog, Stylist Availability Calendar, Appointment Booking & Confirmation Receipt, Profile & Loyalty Reward Points Dashboard.
- **Stylist & Admin Views:** Schedule & Availability Editor, Staff Account Management (Create/Delete Hairdresser), User Directory, and Admin Database Console.

### d. Data-Flow Diagrams (DFD)

#### Full System Data-Flow Diagram
Covers all 8 core system processes—Account Management, User Authentication, Appointment Management, Availability Management, Service Catalog, Reward Points Management, User Information Retrieval, and Database Administration—along with their actors and data stores.

![Full Data Flow Diagram](docs/images/dfd/full-data-flow-diagram.png)

#### Customer Login & Appointment Booking Data-Flow Diagram
Illustrates the end-to-end data flow for a customer authenticating against the database, navigating the home screen, booking an appointment, reserving the time slot, and receiving verification.

![Customer Booking Data Flow Diagram](docs/images/dfd/booking-data-flow-diagram.png)

## 5: Code Documentation

### Viewing the JavaDoc

The complete HTML JavaDoc generated from the SalonApp source code is included in this repository:

- **HTML Documentation Folder:** [`CodeDocumentation/docs/`](CodeDocumentation/docs/) — open [`CodeDocumentation/docs/index.html`](CodeDocumentation/docs/index.html) locally in any web browser for the full interactive Javadoc site (with search, class hierarchy tree, and package navigation).
- **GitHub Viewing:** Complete package summaries, classes, constructors, and method references from the generated JavaDoc are rendered directly below for immediate reading on GitHub.

### Package & Class Overview

| Package | Class | Summary |
| :--- | :--- | :--- |
| `edu.secourse.salonapp` | **`Main`** | Starts the SalonApp console application. |
| `edu.secourse.salonapp.models` | **`User`** *(base)* | Base user storing validated identity (`id`, `name`, `email`, `phoneNumber`) inherited by `Admin`, `Customer`, and `Stylist`. |
| `edu.secourse.salonapp.models` | **`Admin`** *(extends `User`)* | System administrator with administrative role privileges. |
| `edu.secourse.salonapp.models` | **`Customer`** *(extends `User`)* | Salon client who can be associated with appointments. |
| `edu.secourse.salonapp.models` | **`Stylist`** *(extends `User`)* | Salon stylist extending `User` with `specialty` and `available` status. |
| `edu.secourse.salonapp.models` | **`Appointment`** | Links a `Customer`, a `Stylist`, a scheduled `date`, and cancellation status. |
| `edu.secourse.salonapp.services` | **`UserService`** | Manages the in-memory list of salon users (CRUD operations). |
| `edu.secourse.salonapp.services` | **`AppointmentService`** | Manages `Appointment` records (creation, lookup, rescheduling, and cancellation). |
| `edu.secourse.salonapp.controllers` | **`UserController`** | Handles console interaction and input format validation for user management. |
| `edu.secourse.salonapp.controllers` | **`AppointmentController`** | Handles console interaction and input format validation for appointment management. |

### API Reference

<details>
<summary><strong><code>edu.secourse.salonapp</code> — Main</strong></summary>

#### `Main`
Starts the SalonApp console.
- `Main()` — Default constructor.
- `static void main(String[] args)` — Launches the console application.

</details>

<details>
<summary><strong><code>edu.secourse.salonapp.models</code> — User, Admin, Customer, Stylist, Appointment</strong></summary>

#### `User`
Represents a base user in the salon management system. Provides shared identity and contact details inherited by `Admin`, `Customer`, and `Stylist`.
- **Constructors:**
  - `User(String name, String email, String phoneNumber)` — Constructs a new `User` without an assigned ID.
  - `User(String id, String name, String email, String phoneNumber)` — Constructs a new `User` with an explicit ID.
- **Methods:**
  - `String getId()` / `void setId(String id)` — Gets or assigns the unique user identifier.
  - `String getName()` / `void setName(String name)` — Gets or updates the user's full name.
  - `String getEmail()` / `void setEmail(String email)` — Gets or updates the user's email address.
  - `String getPhoneNumber()` / `void setPhoneNumber(String phoneNumber)` — Gets or updates the user's phone number.
  - `String getRole()` — Returns the role name for this user.
  - `protected static String requireNonBlank(String value, String fieldName)` — Validates that a value is neither null nor blank and returns its trimmed form.
  - `protected static String validateEmail(String email)` — Validates that an email is non-blank and contains `@`.
  - `boolean equals(Object o)`, `int hashCode()`, `String toString()`

#### `Admin` *(extends `User`)*
Represents a system administrator in the salon application, extending `User` with administrative role privileges.
- **Constructors:**
  - `Admin(String name, String email, String phoneNumber)` — Constructs a new `Admin` without a preassigned ID.
  - `Admin(String id, String name, String email, String phoneNumber)` — Constructs an `Admin` with a preassigned user ID.
- **Methods:**
  - `String getRole()` — Returns the role identifier for this user (`"Admin"`). *(Inherits all getters, setters, validation, and identity methods from `User`.)*

#### `Customer` *(extends `User`)*
Represents a salon client who can be associated with an appointment. Identity and contact details are inherited from `User`.
- **Constructors:**
  - `Customer(String name, String email, String phoneNumber)` — Creates a customer whose ID can be assigned later with `User.setId(String)`.
  - `Customer(String id, String name, String email, String phoneNumber)` — Creates a customer with an assigned user ID.
- **Methods:**
  - `String getRole()` — Returns this user's role (`"Customer"`). *(Inherits all getters, setters, validation, and identity methods from `User`.)*

#### `Stylist` *(extends `User`)*
Represents a salon stylist who performs services for appointments. Extends `User` with a specialty area and availability flag.
- **Constructors:**
  - `Stylist(String name, String email, String phoneNumber)`
  - `Stylist(String id, String name, String email, String phoneNumber)`
  - `Stylist(String name, String email, String phoneNumber, String specialty, boolean available)`
  - `Stylist(String id, String name, String email, String phoneNumber, String specialty, boolean available)`
- **Methods:**
  - `String getRole()` — Returns the role name (`"Stylist"`).
  - `String getSpecialty()` / `void setSpecialty(String specialty)` — Gets or updates the stylist's area of specialty.
  - `boolean isAvailable()` / `void setAvailable(boolean available)` — Gets or updates whether this stylist is available for booking.
  - `String toString()` *(plus inherited methods from `User`)*

#### `Appointment`
Represents a salon appointment linking a `Customer` with a `Stylist` at a scheduled date and time, along with its cancellation status.
- **Constructor:**
  - `Appointment(int id, Customer customer, Stylist stylist, String date)` — Constructs a new active `Appointment` with the specified details.
- **Methods:**
  - `int getId()` — Returns the unique identifier of this appointment.
  - `Customer getCustomer()` — Returns the customer associated with this appointment.
  - `Stylist getStylist()` / `void setStylist(Stylist stylist)` — Gets or reassigns the stylist for this appointment.
  - `String getDate()` / `void setDate(String date)` — Gets or updates the scheduled date and time.
  - `boolean isCancelled()` / `void cancel()` — Checks cancellation status or marks this appointment as cancelled.
  - `String toString()` — Returns a formatted summary of ID, date, customer name, stylist name, and status.

</details>

<details>
<summary><strong><code>edu.secourse.salonapp.services</code> — UserService, AppointmentService</strong></summary>

#### `UserService`
Manages the in-memory list of salon users.
- **Constructor:** `UserService()`
- **Methods:**
  - `boolean createUser(String name, String email, String phone, String role)` — Creates and stores a new user.
  - `User getUser(String userId)` — Retrieves a user by ID.
  - `List<User> getUsers()` — Returns a snapshot of the current user list.
  - `boolean checkUser(String email, String role)` — Checks whether a user exists with the given email and role.
  - `boolean checkUserById(String id)` — Checks whether a user exists with the given ID.
  - `boolean updateUser(String userId, User updatedUser)` — Replaces an existing user record.
  - `boolean updateUserName(String id, String name)` — Updates a user's name.
  - `boolean updateUserEmail(String id, String email)` — Updates a user's email.
  - `boolean updateUserPhone(String id, String phone)` — Updates a user's phone number.
  - `boolean deleteUser(String userId)` — Deletes a user by ID.

#### `AppointmentService`
Service responsible for managing `Appointment` records, supporting creation, retrieval, rescheduling, and cancellation operations.
- **Constructor:**
  - `AppointmentService(UserService users)` — Constructs a new `AppointmentService` backed by the given `UserService`.
- **Methods:**
  - `boolean createAppointment(String customerId, String stylistId, String date)` — Creates and stores a new appointment if both IDs resolve to valid `Customer` and `Stylist` users.
  - `List<Appointment> getAppointments()` — Returns an unmodifiable snapshot of all appointments, including cancelled ones.
  - `List<Appointment> getAppointmentsForUser(String userId)` — Retrieves all appointments (active and cancelled) where the user is the customer or assigned stylist.
  - `boolean checkByAppointmentId(String id)` — Checks whether an active (non-cancelled) appointment exists with the given ID.
  - `boolean modifyAppointment(String appointmentId, String date)` — Updates the scheduled date and time of an active appointment.
  - `boolean cancelAppointment(String appointmentId)` — Cancels an active appointment by marking it as cancelled.

</details>

<details>
<summary><strong><code>edu.secourse.salonapp.controllers</code> — UserController, AppointmentController</strong></summary>

#### `UserController`
Handles console interaction for user management. Validates input format only; business rules live in `UserService`.
- **Constructor:**
  - `UserController(UserService userService, Scanner scanner)` — Creates a controller using the given service and console input.
- **Methods:**
  - `void run()` — Shows the user menu until the admin chooses to go back.
  - `void createUser()` — Prompts for name, email, phone, and role, then calls `UserService` to create the user.
  - `void updateUser()` — Prompts for an existing user ID and lets the admin update one or all details.
  - `void removeUser()` — Prompts for an existing user ID and removes that user via `UserService`.

#### `AppointmentController`
Handles console interaction for appointment management. Validates input format only; scheduling and business rules live in `AppointmentService`.
- **Constructor:**
  - `AppointmentController(AppointmentService service, Scanner scanner)` — Creates a controller using the given service and console input.
- **Methods:**
  - `void run()` — Shows the appointment menu until the admin chooses to go back.
  - `void createAppointment()` — Prompts for customer, stylist, and date/time, then calls `AppointmentService` to create the appointment.
  - `void listForUser()` — Prompts for a user ID and prints every appointment belonging to that user.
  - `void modifyAppointment()` — Prompts for an existing appointment ID and new date/time, then updates it via `AppointmentService`.
  - `void cancelAppointment()` — Prompts for an existing appointment ID and cancels it via `AppointmentService`.

</details>

## 6: Testing Documentation

### Development & Testing Status

| Requirement | Person | Coding Completed? | Testing Added? | Testing Passed? |
| :--- | :--- | :---: | :---: | :---: |
| User Services | Eden | Completed | Yes | Yes |
| Appointment Service | Eden | Completed | Yes | Yes |
| User Controller | Ruddy | Completed | Yes | Yes |
| Appointment Controller | Ruddy | Completed | Yes | Yes |
| User | Michael | Completed | Yes | Yes |
| Stylist | Michael | Completed | Yes | Yes |
| Admin | Jake | Completed | Yes | Yes |
| Appointment | Julie | Completed | Yes | Yes |
| Customer | Julie | Completed | Yes | Yes |

### Test Plan

These cases cover the Java console prototype. Start each case with fresh test data.

| Test | Steps | Expected Result |
| :--- | :--- | :--- |
| Create a user | Create a customer with valid contact details, then try creating the same customer again. | The first request creates the customer. The duplicate is rejected and the user count stays the same. |
| Update or remove a user | Update an existing user's contact details, then remove the user. | The new details are saved. After removal, the user can no longer be found by ID. |
| Create an appointment | Book an appointment with a valid customer ID, stylist ID, and date/time. Repeat with the IDs swapped. | The valid booking is created. The request with the roles swapped is rejected. |
| List appointments | Look up the booking by customer ID and then by stylist ID. | The booking appears in both lists. An unknown user ID returns an empty list. |
| Modify an appointment | Select an existing booking and enter a new date and time. | The booking is updated successfully. |
| Cancel an appointment | Cancel an active booking by ID, then try cancelling it again. | The first cancellation succeeds. The second is rejected. |

### Testing Results

All **107 JUnit unit tests** across models, services, and controllers pass with zero failures.

| Package | Test Classes | Tests Passed | Status |
| :--- | :--- | :---: | :---: |
| `edu.secourse.salonapp.models` | `AdminTest`, `UserTest`, `SalonAppTest`, `CustomerTest`, `StylistTest` | **57 / 57** | Passed |
| `edu.secourse.salonapp.services` | `AppointmentServiceTest`, `UserServiceTest` | **17 / 17** | Passed |
| `edu.secourse.salonapp.controllers` | `UserControllerTest`, `AppointmentControllerTest` | **33 / 33** | Passed |
| **Total** | **9 Test Classes** | **107 / 107** | **All Passed** |

#### Test 1 — Models Package (57 Passed)
![Test 1 Results — Models](TESTING%20IMAGES/Test1.png)

#### Test 2 — Services Package (17 Passed)
![Test 2 Results — Services](TESTING%20IMAGES/Test2.png)

#### Test 3 — Controllers Package (33 Passed)
![Test 3 Results — Controllers](TESTING%20IMAGES/Test3.png)

### JaCoCo Code Coverage

| Package | Class Coverage | Method Coverage | Line Coverage | Branch Coverage |
| :--- | :---: | :---: | :---: | :---: |
| `edu.secourse.salonapp.models` | 100% (5/5) | 95% (40/42) | 95% (101/106) | 91% (22/24) |
| `edu.secourse.salonapp.services` | 100% (2/2) | 59% (13/22) | 56% (55/98) | 48% (28/58) |

#### Models Package Coverage Report
![Models JaCoCo Code Coverage](TESTING%20IMAGES/ModelsCoverage.png)

#### Services Package Coverage Report
![Services JaCoCo Code Coverage](TESTING%20IMAGES/ServicesCoverage.png)

<div align="center">

*Team JERM · CSC-427 Software Engineering · Fall 2026*

</div>
