Welcome to the HoneyStock wiki!

This Page goes into more detail about this project

------------------------------------

https://nba-apidocumentation.knowledgeowl.com/help
# User Stories
## Logged out user
-	As a user on the home page I should be able to see the home page showing the top 5 players in each category from the previous year.
-	I should be able to select a year from the past 5 years to display the stats from that season.
-	I should be able to click the category name and be taken to a page for that category which shows the top 25 players in that category with more details.
-	From the home page or the category page I should be able to click on a player and be taken to the individual player’s page.
- I should be able to search for a player by name

## Logged in user
- Player Page 
 - As a logged in user I should be able to create a post on a player’s page or reply to an existing post.
 - I should be able to like a player.
- Profile Page
 - As a logged in user I should be able to go to my profile page.
 - I should see my top 5 players list.
 - I should be able to see my posts.  
 - I should be able to add and remove players from my top 5 list.
 - Clicking on a post should take me to the corresponding player's page.

# Feature list
## Full CRUD
### Player Posts
-	Create a post on a player’s page
-	Read existing posts on player’s page
-	Edit your post
-	Delete your post
## Partial CRUD
### Top 5 list
-	Add players to your top 5 list
-	Remove players from your top 5 list
-	Change the order of your list
### Player likes
-	Users should be able to add a ‘like’ to a player
-	Users should be able to remove a ‘like’
-	Users should be able to see how many ‘likes’ a player has.
### Player Search
-  Users should be able to search for a player by name

# Frontend Layout/Routes
## Home Page `/`
- Contains Nav bar with login/logout and signup options
- Contains selected categories with top 5 ranked players from previous season
- Contains player search
## User Profile Page `/current`
- Contains users top 5 list
- Displays all user posts
## Player Page `/players/:playerId`
- Displays stats of selected player
- Displays number of likes player has
- Displays user posts

# Backend Routes
## Endpoints Requiring Authentication
All endpoints involving creating, updating, or deleting require authentication.
**Error Response:**
-	**Status Code:** 401
-	
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  { "message": "Authentication required" }
  ```
## Endpoints Requiring Proper Authorization
Endpoints where a logged-in user does not have permission to modify or view another user’s portfolio.
**Error Response:**
- **Status Code:** 403
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  { "message": "Forbidden" }
  ```
## User Posts

