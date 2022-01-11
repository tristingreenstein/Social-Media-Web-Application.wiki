Welcome to the Social-Media-Web-App wiki!

To start off, let me explain to you the difference between .js and .jsx
For all intents in purposes they are the exact same thing, except jsx is react specific. It is useful to use jsx when importing pages through the <fileName/> feature of react.
### File Structure:
Social-Media-Web-App/

```
-- client/
   -- public/
      -- assets/ "Here is where profile and canvas images are stored. This data is used in dummyData.js and Post.jsx
      -- index.html "This is what someone will see if the react page cant load or you do not have javascript installed"
   -- src/
      -- assets/ "Stores assets used in the creation of the web app"
      -- components/
         -- pages/ "Main pages that are not imported into each other"
            -- Home.jsx "First loaded page initially, calls Sidebar.jsx, Feed.jsx, and Rightbar.jsx"
            -- Login.jsx "Simple compared to the other pages, simply has an input form to login"
            -- Profile.jsx "User profile page, calls Sidebar.jsx, Feed.jsx, and Rightbar.jsx. Rightbar is different from Home.jsx as it includes personal information and friend list. Details in Rightbar.jsx"
            -- Register.jsx "A copy of Login.jsx with a few changes"
         -- CloseFriend.jsx "Takes in user from dummyData.js and sends out a styled profile picture and name"
         -- Feed.jsx "Calls Post.js and Share.jsx and is fed Posts from dummyData.js"
         -- Online.jsx "Pretty close to CloseFriend.jsx except this shows a green bubble when a user is active"
         -- Post.jsx "Contains the template for a post in the feed, ProfilePic, Username, Description, Image, Like Counter"
         -- Rightbar.jsx "Calls Online.jsx and is fed in Users from dummyData.js"
         -- Share.jsx "Form for creating a post in Post.jsx"
         -- Sidebar.jsx "Calls CloseFriend.jsx and is fed in Users from dummyData.js"
         -- Topbar.jsx "Navigation and search bar for web app"
      -- styles/ "Contains all style files for each js and jsx page"
      -- utils/
      -- App.js "Purpose is to call other js files to implement web app"
      -- dummyData.js "A file storing generated Users and Post to test front page functionality"
      -- index.js "Here initializes react and pushes App.js to the front page"
-- server
   -- models/
      -- Post.js
      -- User.js
   -- node_modules/
   -- public/images/
   -- routes/
      -- auth.js
      -- post.js
      -- users.js
   -- .env
   -- Procfile "initilization settings for Heroku"
```
# Breakdown by File
## Home.jsx
![Home Page Breakdown by File](https://cdn.discordapp.com/attachments/523294268488548365/914934669139656744/unknown.png)
## Share.jsx
![Share.jsx](https://cdn.discordapp.com/attachments/523294268488548365/914953314070831154/unknown.png)
## Post.jsx
![Post.jsx](https://cdn.discordapp.com/attachments/523294268488548365/914953428776677447/unknown.png)
## Register.jsx 
![Register Page](https://cdn.discordapp.com/attachments/523294268488548365/914960290557337670/unknown.png)
## Login.jsx
![Login Page](https://cdn.discordapp.com/attachments/523294268488548365/914960358710575154/unknown.png)
## Profile.jsx
![Profile Page Breakdown](https://cdn.discordapp.com/attachments/523294268488548365/914959991855783936/unknown.png)