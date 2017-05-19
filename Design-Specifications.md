# General requirements

## Name of the app:

IT-support tool

## Users:

Company employees and IT-personnel

## Needs, purpose:

The purpose of the application is to allow users to send support requests to the IT-personnel who can view all requests through the application. The application should allow the users to create these tickets with information about their issues.

# User-stories for user "Employee" identifying <font color="red">entities</font>, attributes and operations

## 1. Creating an account

The user has an IT related issue and requires help from the IT-department. If they don’t already have a user for the system they have to create it. They have to input their first name and last name, email and password. They can’t create new user if the email is already taken.

## 2. Logging in

Once the user has an account they can login using their email and password. An error message is given if the given information are incorrect. 

## 3. Checking their own tickets

When then user has logged in the system will show them their own active tickets. Clicking these will open a new window displaying information about the ticket. These include the creator of said ticket, title, description, timestamp of when the ticket was created and who has been assigned to handle the ticket.

## 4. Creating a new ticket

The users can also create new tickets. When creating a new ticket the user has to input a title for the request and a description of the problem. As the ticket is created a timestamp will be added that can be used to see when it was created.

## 5. Editing an existing ticket

Users can always edit tickets created by them.

## 6. Deleting existing tickets

Users can delete any tickets created by them.



