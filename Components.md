# Main Component - 
The main component contains the router defining the URL paths and their corresponding components to be rendered per path. 
* http://localhost:3000/          renders the login component 
* http://localhost:3000/feed      renders the feed container component 
* http://localhost:3000/forum     renders the forum container component 
* http://localhost:3000/question  renders the rich text editor component  

# Navbar Component -
The navbar component includes an appbar and a drawer that appears on the left side of the browser UI. The navbar and drawer currently possess the following functionalities:
* Points Display 
* log Out 
* Drawer open and close 
* Navigation links 

# Login Component - 
Currently the login component takes an RSS user's email and password as input and does a history push to /feed after returning the following items: 
* JSON Web Token
* Admin Designation 
* User Email 
* User First Name
* User Last Name 
* User Points
* User Profile Picture 
* User RSS Account Id
* User Id 

# Breadcrumb Bar Component - 
The Breadcrumb Bar Component sits below the navbar on all current pages and displays the current path beyond http://localhost:3000/ as a link to itself. 

# Feed Components -
### 1. Feed Container Component: 
### 2. Feed Box Component : 


## Forum Components - 
### 1. Forum Container Component 
### 2. Forum Question Component 
### 3. Forum Answer Component 
### 4. Forum Accepted Answer Component 

