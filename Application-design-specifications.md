# General requirements

## Name of the app:

Support Tool - STool

## Users:

Company employees and IT-personnel

## Needs, purpose:

The purpose of the application is to allow users to send support requests to the IT-personnel who can view all requests through the application. The application should allow the users to create these tickets with information about their issues as well as edit and remove tickets.

# User-stories for user "Employee" identifying **entities** , _attributes_ and `operations`

## 1. Creating an account

In order to create **support requests** , the **user** has to first `create` an **account**. They must input their _email, password, first name and last name_ to the **registration window** and `submit` the form.

## 2. Logging in

Once the user has an **account** they can `login` using their _email and password_. An error message is given if no user is found. 

## 3. Checking their own tickets

When then user has logged in the `system will show them their own active tickets`. Clicking these will open a new window displaying information about the ticket. These include the _creator of said ticket, title, description and a timestamp_ of when the ticket was created.

## 4. Creating a new ticket

The users can also `create new tickets`. When `creating` a new ticket the user has to input a _title for the request and a description of the problem_. As the ticket is created a `timestamp` will be added that can be used to see when it was created.

## 5. Editing an existing ticket

Users can always `edit tickets` they have created by `clicking` them. A new window will appear displaying information about the ticket. `Editing` said information and clicking "ok" will submit the changes to the **database**.

## 6. Deleting existing tickets

Users can `delete` any tickets created by them. When `editing `an existing ticket they can click "delete" to remove the ticket.

# User-stories for user "Admin" identifying **entities**, _attributes_ and `operations`

## 1. Creating an account

**Admins** can `register `with new **credentials** similarly to **normal users**. Registering requires the admins to `input `their _email, password, first name and last name_ to the **registration window**.

## 2. Logging in

**Admin** can `login` after they have registered. They login using _email and password_.

## 3. Viewing tickets

The admins have access to all **tickets** and can `view their details` by clicking them. The admins can also `filter` which tickets are shown using **buttons** above the list.

## 4. Creating a new ticket

The admins `can create` new **tickets**. Giving them a _title and a description_. New tickets are created by `clicking` the **"New ticket" button**.

## 5. Editing a ticket

Admins `can edit` all **tickets** regardless of who created them. Clicking a ticket will view its details. These **details** can be `edited` and the update is done by clicking **the "Submit" button**.

## 6. Deleting a ticket

Admins can choose to `delete` any ticket regardless of who created it. While viewing tickets details clicking **the "Delete" button** will delete the ticket.

# Class designs

![Java Classes](http://i.imgur.com/Pa7W2o2.png)
