# Splash Page

## Log In
- Modal: 
  - email, username, password
  - link for "/signup" to sign up

## Log Out
- Button displayed on every page in the nav bar

# Servers
- /discover
  - Page to see all the available servers to join
  - When clicking on a server, a modal will pop up asking if the user would like to "Join" 
    - If the user is not logged in, the user will be redirected to the sign up page

# Channels
- /channels/:serverId/:channelId 
  - Every time the user enters a server and clicks on a channel, the live chat will appear

# Direct Messages(Private Server)/Home
- /channels/@me/
  - Upon logging in, users will be redirected to their private server where they can send direct messages
  - The logged in user can click on a user that they want to send a direct message to 
    - they will be redirected to /channels/@me/:recipientId and the live messaging component will appear









