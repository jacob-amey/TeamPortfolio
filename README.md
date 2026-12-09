<<<<<<< HEAD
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

| **Use Case Name** | User Login (UTC - 1) |
| --- | --- |
| **Description** | Customers, admins and hairdressers must be able to login. |
| **Preconditions** | 1. User must have an account previously made<br>2. User must enter in the correct credentials |
| **Workflow** | 1. User gets sent to the login page upon entering website domain<br>2. User must enter in username and password<br>3. User must click the "Login" button<br>4. User must authenticate using their previously created authentication method |

| **Use Case Name** | User Auth. (UTC - 2) |
| --- | --- |
| **Description** | Customers, admins and hairdressers must select and set up their preferred authentication method. |
| **Preconditions** | 1. User must have an account previously created.<br>2. User must be logged in using their username and password<br>3. User must have a device or account to provide secondary authentication |
| **Workflow** | 1. User creates an account and clicks create account<br>2. User is prompted to select their preferred method either phone, authentication app, or email.<br>3. User enters the information required for the selected authentication method.<br>4. User is sent a verification code.<br>5. User enters the verification code or approves the request on their end.<br>6. User's information is verified by system. |

| **Use Case Name** | User Authentication Validation (UTC - 3) |
| --- | --- |
| **Description** | Customers, admins and hairdressers must authenticate after logging with their preferred method |
| **Preconditions** | 1. User must have an account previously created.<br>2. User must be logged in using their username and password<br>3. User must have a device or account to provide secondary authentication |
| **Workflow** | 1. User logs into existing account<br>2. User is sent a verification code to previously selected method<br>3. User enters in verification code to login portal<br>4. User's information is verified by system |

| **Use Case Name** | Make an appointment (UC-4) |
| --- | --- |
| **Description** | A client books an appointment for themselves, or a hairdresser or admin books an appointment for a client. The system checks availability, saves the appointment, and sends confirmation. |
| **Preconditions** | 1. The person making the appointment has an existing client, hairdresser, or admin account.<br>2. The client receiving the appointment has an existing client profile.<br>3. The hairdresser's working hours and available services have been entered into the system.<br>4. A hairdresser booking for a client is authorized to manage appointments for that client. |
| **Workflow** | 1. The client, hairdresser, or admin enters their username and password.<br>2. The system validates the login information and identifies the user's role.<br>3. The user selects "Make an Appointment." For a client, the system uses their own client profile. A hairdresser or admin selects the client receiving the appointment.<br>4. The user selects a service, hairdresser, and date.<br>5. The system displays available appointment times for the selected service within the hairdresser's hours.<br>6. The user selects an available time.<br>7. The system displays the appointment details, including the client, service, hairdresser, date, and time.<br>8. The user reviews the details and confirms the booking.<br>9. The system rechecks availability and saves the appointment to the client's appointment list and the hairdresser's calendar.<br>10. The system displays a booking receipt and sends confirmation to the client and a notification to the hairdresser. |
| **Results** | 1. An appointment has been created for the client, either by the client, a hairdresser, or an admin.<br>2. The appointment appears in the client's appointment list and the hairdresser's schedule.<br>3. The appointment's time slot is reserved for its full duration.<br>4. The client receives confirmation, and the hairdresser receives a notification. |
| **Alternates** | 1. The username or password is incorrect in step 2. The system displays an error and allows the user to retry.<br>2. The selected client profile cannot be found, or the hairdresser is not authorized to book for that client, in step 3. The system prevents the booking and asks the user to select an eligible client.<br>3. Required appointment information is missing or invalid in steps 4 or 6. The system identifies the problem and asks the user to correct it.<br>4. No suitable appointment times are available in step 5. The system asks the user to select another date or hairdresser.<br>5. The user chooses not to confirm the booking in step 8. The system returns to appointment selection or exits without creating an appointment.<br>6. The selected time becomes unavailable before the appointment is saved in step 9. The system does not create the appointment and asks the user to select another time.<br>7. The system cannot save the appointment in step 9. The system reports that the booking was unsuccessful and allows the user to retry.<br>8. The appointment is saved, but a confirmation or notification cannot be delivered in step 10. The appointment remains booked, and its details remain available in the system. |
| **Entities Involved** | Client, Hairdresser, Admin |

| **Use Case Name** | See hairdresser availability (UC-5) |
| --- | --- |
| **Description** | A client views a hairdresser's available appointment times. A hairdresser views their own schedule and availability. An admin views schedules and availability for any hairdresser in the salon. |
| **Preconditions** | 1. The person viewing availability has an existing client, hairdresser, or admin account.<br>2. The hairdresser has an existing profile and working hours recorded in the system.<br>3. Existing appointments and unavailable periods are recorded in the hairdresser's schedule. |
| **Workflow** | 1. The client, hairdresser, or admin enters their username and password.<br>2. The system identifies the user's role.<br>3. The user selects "View Availability" or "View Schedule."<br>4. The client selects a hairdresser to view, the hairdresser accesses their own schedule, or the admin selects any hairdresser or all hairdressers.<br>5. The user selects a date or a daily, weekly, or monthly view.<br>6. The system shows the relevant working hours, existing appointments, and unavailable periods.<br>7. The system displays available appointment times. Hairdressers and admins also see appointment details within their permitted access; clients see availability without other clients appointment details. |
| **Results** | 1. The client can see available appointment times for a selected hairdresser.<br>2. The hairdresser can view their own appointments and availability by day, week, or month.<br>3. The admin can view schedules and availability for individual hairdressers or the entire salon.<br>4. The user can proceed to booking after identifying a suitable time. |
| **Alternates** | 1. The username or password is incorrect in step 2. The system displays an error and allows the user to retry.<br>2. The selected hairdresser cannot be found in step 4. The system asks the user to select another hairdresser.<br>3. The user attempts to access a schedule outside their access in step 4. The system denies access.<br>4. The date or date range is invalid in step 5. The system asks the user to correct the selection.<br>5. The system cannot retrieve the schedule in step 6. The system displays an error and allows the user to retry.<br>6. No appointment times are available for the selected period in step 7. The system displays "No available appointments" and allows the user to choose another period or hairdresser. |
| **Entities Involved** | Client, Hairdresser, Admin |

| **Use Case Name** | Cancel Appointment (UC-6) |
| --- | --- |
| **Description** | A client cancels their own upcoming appointment, a hairdresser cancels an upcoming appointment assigned to them, or an admin cancels any upcoming appointment in the salon. |
| **Preconditions** | 1. The person requesting cancellation has an existing client, hairdresser, or admin account.<br>2. The appointment exists and is scheduled for a future date and time.<br>3. The appointment has not already been canceled or completed.<br>4. The person requesting cancellation is authorized to manage the appointment. |
| **Workflow** | 1. The client, hairdresser, or admin enters their username and password.<br>2. The system submits the login information and identifies the user's role.<br>3. The system displays the upcoming appointments the user is allowed to manage.<br>4. The user selects an appointment and chooses "Cancel Appointment."<br>5. The system displays the appointment details and asks the user to confirm cancellation.<br>6. The user confirms the cancellation.<br>7. The system verifies that the appointment is still active and that the user has permission to cancel it.<br>8. The system marks the appointment as canceled, updates the client's appointment list, and releases the reserved time in the hairdresser's schedule.<br>9. The system displays confirmation to the user and sends cancellation notifications to the client and the assigned hairdresser. |
| **Results** | 1. The selected appointment is marked as canceled.<br>2. The appointment no longer appears as an active booking.<br>3. The reserved time is released in the hairdresser's schedule.<br>4. The client and hairdresser receive cancellation notifications.<br>5. The canceled appointment record is retained for reference. |
| **Alternates** | 1. The username or password is incorrect in step 2. The system displays an error and allows the user to retry.<br>2. The user has no upcoming appointments within their permitted access in step 3. The system displays a message indicating that there are no appointments to cancel.<br>3. The user does not confirm cancellation in step 6. The appointment remains scheduled.<br>4. The appointment cannot be found or has already been canceled or completed in step 7. The system informs the user and makes no further change.<br>5. The user no longer has permission to cancel the appointment in step 7. The system denies the cancellation.<br>6. The system cannot save the cancellation in step 8. The appointment remains scheduled, and the system reports that cancellation was unsuccessful.<br>7. The cancellation is saved, but a notification cannot be delivered in step 9. The appointment remains canceled, and its updated status remains visible in the system. |
| **Entities Involved** | Client, Hairdresser, Admin |

| **Use Case Name** | Change Availability (UC-7) |
| --- | --- |
| **Description** | Enables a Hairdresser to update their working hours, shifts, and unavailable time slots, or allows an Administrator to adjust schedule availability on behalf of any hairdresser. |
| **Preconditions** | 1. The actor (Hairdresser or Admin) is logged in and authenticated.<br>2. The target hairdresser account is active in the salon management system. |
| **Workflow** | 1. Actor navigates to the Schedule Management / Availability section.<br>2. System displays the current weekly and monthly availability schedule.<br>3. (If Administrator) Administrator selects the specific hairdresser from a staff dropdown list.<br>4. Actor selects a specific date or recurring weekly timeframe to edit.<br>5. Actor updates the availability parameters (shifts, start/end hours, or blocks off specific dates/times for time-off).<br>6. Actor reviews and submits the updated availability.<br>7. System verifies that the requested changes do not conflict with existing, confirmed customer appointments.<br>8. System updates the schedule in the database.<br>9. System displays a confirmation notification: "Availability successfully updated." |
| **Results** | 1. Availability has been changed |
| **Alternates** | 1. **Conflict with Existing Appointments:**<br>&nbsp;&nbsp;1. System detects one or more confirmed customer appointments scheduled during the newly marked unavailable hours.<br>&nbsp;&nbsp;2. System displays an alert listing all conflicting appointments and blocks automatic saving.<br>&nbsp;&nbsp;3. System prompts the actor to choose:<br>&nbsp;&nbsp;&nbsp;&nbsp;- Reschedule/Cancel Appointments: Re-routes actor to the appointment management screen to handle affected clients first.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Discard Changes: Cancels the edit and restores previous working hours.<br>2. **Invalid Time Entry:**<br>&nbsp;&nbsp;1. Actor inputs an invalid shift (e.g., end time set earlier than start time).<br>&nbsp;&nbsp;2. System flags the invalid field, prevents submission, and displays an inline error: "End time must be after start time." |
| **Entities Involved** | Hairdresser, Administrator |

| **Use Case Name** | Access User Information (UC-8) |
| --- | --- |
| **Description** | Allows Customers to view their personal profile, contact information, booking history, and loyalty reward points. Allows Administrators to look up, view, and inspect profile details for all registered system users (Customers, Hairdressers, and Admins). |
| **Preconditions** | 1. The actor is authenticated and has an active session.<br>2. Role-based access controls (RBAC) are enforced by the system. |
| **Workflow** | 1. **Path A: Customer Accessing Own Information**<br>&nbsp;&nbsp;1. Customer selects My Profile / Account Details from the navigation menu.<br>&nbsp;&nbsp;2. System retrieves the customer's account data based on their logged-in user ID.<br>&nbsp;&nbsp;3. System displays the profile information:<br>&nbsp;&nbsp;&nbsp;&nbsp;- Full Name, Email, Phone Number, and Preferred Authentication Method.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Total accumulated Reward Points.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Past and upcoming appointment history.<br>2. **Path B: Administrator Accessing Any User Information**<br>&nbsp;&nbsp;1. Administrator navigates to the User Management / Directory tab.<br>&nbsp;&nbsp;2. System displays a user search interface with filters (User Role, Account Status, Name, Email).<br>&nbsp;&nbsp;3. Administrator inputs search criteria (e.g., customer name or email) and submits.<br>&nbsp;&nbsp;4. System queries the database and displays a list of matching user accounts.<br>&nbsp;&nbsp;5. Administrator selects a specific user record.<br>&nbsp;&nbsp;6. System displays the complete user file, including profile information, appointment records, reward point balance, and role permissions. |
| **Results** | 1. User information is accessible |
| **Alternates** | 1. **Path B - 4a. No Matching User Record Found:**<br>&nbsp;&nbsp;1. System detects no user records matching the search criteria.<br>&nbsp;&nbsp;2. System displays a notification: "No users found matching your search. Please check the spelling or search parameters."<br>2. **1a/2a. Session Expiration / Unauthorized Access:**<br>&nbsp;&nbsp;1. System detects an expired token or an attempt by a standard user to view another user's restricted profile.<br>&nbsp;&nbsp;2. System terminates unauthorized request and redirects to the login screen with an error message: "Session expired or access denied." |
| **Entities Involved** | Customer, Administrator |

| **Use Case Name** | Change Password (UC-9) |
| --- | --- |
| **Description** | Allows an authenticated user of any role to update their current password to a new, secure password. |
| **Preconditions** | 1. The user has successfully logged in and is authenticated. |
| **Workflow** | 1. User navigates to Account Settings and selects Security & Password.<br>2. System renders the password change form with three inputs:<br>&nbsp;&nbsp;- Current Password<br>&nbsp;&nbsp;- New Password<br>&nbsp;&nbsp;- Confirm New Password<br>3. User enters their current password, inputs a new password, and confirms the new password.<br>4. User clicks Save Password.<br>5. System verifies that the supplied current password matches the active password stored in the database.<br>6. System validates that the new password satisfies system complexity requirements (minimum 8 characters, uppercase, lowercase, number, special character) and differs from the current password.<br>7. System verifies that the "New Password" and "Confirm New Password" fields match.<br>8. System securely hashes and stores the new password in the database.<br>9. System displays a success banner: "Your password has been successfully changed."<br>10. System sends a confirmation alert email to the user's registered address. |
| **Results** | 1. User Password has been changed |
| **Alternates** | 1. **5a. Incorrect Current Password:**<br>&nbsp;&nbsp;1. System identifies that the current password does not match the database record.<br>&nbsp;&nbsp;2. System displays an error: "The current password you entered is incorrect."<br>&nbsp;&nbsp;3. The new password fields are cleared, and the form remains on the screen.<br>2. **6a. Password Does Not Meet Complexity Rules:**<br>&nbsp;&nbsp;1. System validates the new password and finds missing requirements (e.g., too short, no number).<br>&nbsp;&nbsp;2. System highlights the missing criteria and displays: "Password must contain at least 8 characters, one number, and one special character."<br>3. **7a. Passwords Do Not Match:**<br>&nbsp;&nbsp;1. System detects that "New Password" and "Confirm New Password" entries are not identical.<br>&nbsp;&nbsp;2. System displays an error: "New passwords do not match. Please re-enter."<br>&nbsp;&nbsp;3. Form focus returns to the confirmation field. |
| **Entities Involved** | Customer, Hairdresser, Administrator |

| **Use Case Name** | Confirm message for booking (UC-10) |
| --- | --- |
| **Description** | User receives a confirmation message with the details of their appointment, e.g. User's Name, Appointment's Date and the Hairdresser assigned. |
| **Preconditions** | 1. User has a valid account.<br>2. User has selected an offered service.<br>3. User selected an available time. |
| **Workflow** | 1. User booked an appointment.<br>2. User receives a email with their appointment information. |
| **Results** | The user has received and confirmed their appointment |
| **Alternates** | 1. The user has not booked an appointment, so he has to book one.<br>2. The user has not received the confirmation message, they can go to the appointment section to make sure they have the appointment |
| **Entities Involved** | User, User appointments, Available times, Confirmation Message |

| **Use Case Name** | Password Mismatch (UC-11) |
| --- | --- |
| **Description** | If when logging in either Admin, Hairdresser or User password does not match, they received a error message. |
| **Preconditions** | User has put the incorrect password |
| **Workflow** | 1. User access to the system<br>2. Puts it his email or username<br>3. Put it his password<br>4. API goes to check for the credentials<br>5. Does not find it<br>6. Return to the user the following message "Either username or password is wrong, please enter it again".<br>7. Also, a counter of remaining logging attemps appears in the screen, so the user knows how many attemps has before it has to reset their credentials. |
| **Results** | Receives an error, letting know that their credentials does not match. |
| **Alternates** | 1. User is unable to reset his own password, so has to contact the admin for help |
| **Entities Involved** | User, Logging service, admin. |

| **Use Case Name** | Password mismatch when creating account (UC-12) |
| --- | --- |
| **Description** | When self creating account the password put in password does not match the password in confirmed password. |
| **Preconditions** | 1. User or Admin has to be creating an account<br>2. Password has to be valid<br>3. Both passwords have to be different |
| **Workflow** | 1. User or Admin ()clicks on the sign up button<br>2. User or Admin fills out their information<br>3. User or Adminfill out the password box<br>4. User or Admin fill out the confirmed password box<br>5. System compares both password<br>6. Find mismatch<br>7. Notify the user |
| **Results** | User gets notify that they have put different password in both inputs. |
| **Alternates** | No alternates |
| **Entities Involved** | User, Admin, System |

| **Use Case Name** | Create Hairdressers account (UC-13.1) |
| --- | --- |
| **Description** | Admin must be able to create account for their hairdresses |
| **Preconditions** | 1. Must be admin<br>2. Must have the required information of the hairdresser |
| **Workflow** | 1. Admin loggin with their credentials<br>2. Go to the hairdresser section<br>3. Click on create<br>4. Fill out the hairdresser information<br>5. Create a temporary password<br>6. Send the information to the hairdresser |
| **Results** | A hairdresser account has been created. |
| **Alternates** | 1. Cannot create, so it generates temporary registration link for the hairdresser, so they can create their own account. |
| **Entities Involved** | Hairdresser, Admin |

| **Use Case Name** | Delete Hairdresser account (UC-13.2) |
| --- | --- |
| **Description** | Admin is able to delete hairdresser accounts |
| **Preconditions** | 1. Be logged in as a admin<br>2. The hairdressers does not have any appointment assigned<br>3. The hairdressers account has been inactive at least 2 weeks |
| **Workflow** | 1. Logging with admin credentials<br>2. Go to the hairdresser section<br>3. Click on hairdressers account<br>4. Find the desired target<br>5. Click on delete<br>6. Check the warning checkbox<br>7. Click on submit |
| **Results** | The hairdresser account will be deleted. |
| **Alternates** | 1. Cannot find the hairdresser account, it has to see if was not deleted before, by going into the account deleted log. |
| **Entities Involved** | Admin, Hairdresser |

| **Use Case Name** | View list of services (UC-14) |
| --- | --- |
| **Description** | User, Admin or Hairdresser is able to see the list of services. |
| **Preconditions** | 1. Must be logged in to the app |
| **Workflow** | 1. User, Admin or Hairdresser logs in.<br>2. Go to available hairdressers<br>3. See the list of services |
| **Results** | They are able to see all the available services |
| **Alternates** | 1. There is not hairdressers, so there would be automatically displayed, but not able to select any service. |
| **Entities Involved** | Admin, User, Hairdresser, Availability calendar |

| **Use Case Name** | Running Total of Rewards Points (UC-15) |
| --- | --- |
| **Description** | Keeps track of the total reward points accumulated by the customer for services received. |
| **Preconditions** | 1. Must have a valid customer or admin account.<br>2. The User must be logged into the system.<br>3. A valid record must exist for the Customer with a filed for the total of rewards points accumulated. |
| **Workflow** | 1. Customer logs into the Hair salon system with username and password.<br>2. The system verifies correct username and password and the two factor authentication.<br>3. Displays relevant customer information on dashboard.<br>4. The Customer selects Reward points,<br>5. The system gets the customer record<br>6. System gets the current reward total points.<br>7. System displays the current points for the customer to see.<br>8. When there is a service completed, the system updates reward points earned based on service provided.<br>9. System adds the updated rewards points for customer.<br>10. System vslidates the updated total reward points to customers record.<br>11. System saves the updated reward point. |
| **Results** | 1. The Customers record has the updated point total based on services completed and the total of reward points is up to date. |
| **Alternates** | 1. The password or username in Step 1 is incorrect. System to Display an error and customer tries logging in again.<br>2. The system cant verify via 2FA in step 2.<br>3. The system cannot locate a Customer record in step 5.<br>4. System displays 0. If in step 6 customer has no reward points.<br>5. If the service isn't eligible for points the system does not change the customers cumulative reward total. |
| **Entities Involved** | Customer, customer record, reward points, services. |

| **Use Case Name** | Administrator Database Management (UC-16) |
| --- | --- |
| **Description** | Allows the administrator to add, update, or retrieve information in the hair salon database by using SQL queries. |
| **Preconditions** | 1. Admin must have a valid account.<br>2. The Admin must be logged into the Hair salon system.<br>3. The Admin must have required permissions to access or modify the database.<br>4. Hair salon database must be available and connected to the system. |
| **Workflow** | 1. The administrator logs into the hair salon system using username and password.<br>2. THe sytem validates the Admininstrators loggin password and 2FA.<br>3. The system verifies the Admin credentials.<br>4. Adminstrator dashboard is displayed.<br>5. ADminstrator selects to acces the relevant information in the database.<br>6. The sytme allowd the adminstrator to enter a SQL query,update or insert.<br>7. THe admin enters an SQL commnad.<br>8. System validates SQL command<br>9. System then locates the correct database or record based on the command.<br>10. The system then executes command.<br>11. The system diplays relevant information.<br>12. IF the admin performs an update, system modifies the correct record.<br>13. If the admin does an insert, the System creates a new record with relevant information.<br>14. The system saves changes made to database.<br>15. The system alerts the admin al l relevant operations were successfully completed. |
| **Results** | 1. The database information has been retrieved, inserted or updated correctly.<br>2. Changes made by the Admin are saved to the Hair salon database. |
| **Alternates** | 1. The password or username in Step 1 is incorrect. System to Display an error and Admin tries logging in again.<br>2. The system cant verify Admin via 2FA in step 2.<br>3. The user doesn't have admin privileges required in step 3. System denies acess to the database management system.<br>4. The SQL entered in step 7 has an error. The system displays error message and command is not executed.<br>5. During a query or update the relevant record could not be accessed.<br>6. An insert couldn't be completed, due to required information missing or incorrect.<br>7. The database is unavaible. |
| **Entities Involved** | Administrator, Hair salon database. Customer record, Appointment record. Service record. Reward points record. |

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

### Graphic User Interface Smaller Screen
![Graphic User Interface Smaller Screen](./GUI/GUI.jpeg)

### Graphic User Interface Bigger Screen
![Graphic User Interface Bigger Screen](./GUI/GUIBigger.jpeg)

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
=======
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
>>>>>>> origin/main
