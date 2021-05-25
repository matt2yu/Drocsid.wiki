_Drocsid is a clone of Discord - a voice, video and text communication service used by over a hundred million people to hang out and talk with their friends and communities._

## MVP List
### 1. Hosting on Heroku (0.5 days)
### 2. Splash/User Authentication (1 day)
* Landing page (root route url) will render differently for logged in vs logged out users.
* User can sign up to create a new account and login or logout of an existing account.
* Users can upload a profile picture (optional)
* Users can demo an existing account to login with full site functionality
* Users attempting to sign up or login with invalid credentials will be displayed corresponding error messages and redirected back to the previous page
* Users will not be able to access Drocsid's services without being logged in or using the demo account.
### 3. Servers
* Users can create servers.
* Users can delete servers they created.
* Users can join, leave, and invite other users to a server.
* Member list feature is shown on server show page.
### 4. Channels
* Channel routes will be nested through a server's.
* Channels will save their respective message history with timestamps.
* Servers display all their channels and will have a minimum of one text channel.
* Users will see be displayed the 'general' text channel when entering a server.
* Users who have an admin role can create, update, and delete existing channels.
### 5. Messages
* Users can send messages in a text channel via 'enter' key
* Users can delete or edit their previous messages
* Text channels will update and render new messages in channel in real time
### 6. Direct Messages 
* Users will have access to their direct messages via a home envelope icon 
* Users can send private messages to other users
* Users can send private messages in a group chat room
* Users can access their direct messages via clicking a server member's icon 
### 7. Production README (0.5 days)

## Bonus Features
voice channels, voice + video channels, profile pictures, send gifs/emojis/stickers, server invitation link, mention other users or roles, create and assign roles outside of admin and member, mutual friends and servers same as Discord, add/remove/block an existing user, pin messages, (more to come...)