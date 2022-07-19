# User Stories

## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - When I'm on the /signup page:
        - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the sign-up form.
            - Accord should take me to the `/servers` page so that I can browse servers to join
            - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the sign-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When I'm on the /login page:
        - I would like to be able to enter my email and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the log-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo Login
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    - When I'm on either the /signup or /login pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
            - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
        - I can log out of my account and be redirected to a page displaying popular servers.
            - So that I can easily log out to keep my information secure.


## Servers

### View
- As a user, I want to browse different servers that other users have created.
    - When I'm on the `/all` servers page:
        - As an unregistered and unauthorized user:
            - If I click the **Join** button on a server, I will be redirected to the `/login` page
            - If I don't have an account already, I can click the "Do not have an account?" button to create a new account
        - As a logged in user: 
            - If I click the **Join** button on a server, I will be sent an invite to the server
                - I can click "Accept Invite" or "Cancel"
- As a logged in user:
    - When I'm on the navbar:
        - I want to see all the servers that I have joined
        - I want to see the "Explore" tab to find new servers to join

### Create
- As a registered user:
    - When I'm on the navbar:
        - I want to see the "Create a Server" button to create my own server
            - Upon creation, the newly created server should appear in my navbar

### Update
- As a registered user and an owner of a server:
    - When I'm in my own server:
        - I want to be able to edit details about the server
            - Such as server name and description

### Delete
- As a registered user and an owner of a server:
    - When I'm in my own server:
        - I want to be able to delete the server


## Channels Within Servers

### View
- As a registered user and a member of a server:
    - When I'm in the server:
        - I want to be able to view the list of channels in a navbar fashion

### Create
- As a registered user and a owner of a server:
    - When I'm in the server:
        - I want to be able to create new channels

### Update
- As a registered user and a owner of a server:
    - When I'm in the server:
        - I want to be able to edit previously made channels
            - I would like to change details such as channel name and channel topic

### Delete
- As a registered user and a owner of a server:
    - When I'm in the server:
        - I want to be able to delete channels


## Live Chat

### View
- As a registered user and a member of a server:
    - When I'm in a channel in the server:
        - I want to be able to view the live chat and message history

### Create
- As a registered user and a member of a server:
    - When I'm in a channel in the server:
        - I want to be able to chat with other users


## Direct Messaging via Private Servers

### View
- As a registered user:
    - When I'm in my home directory:
        - I want to be able to view direct messages that other users have sent me

### Create
- As a registered user:
    - When I'm in my home directory:
        - I want to be able to initiate a direct message with another user
            - Given their username
