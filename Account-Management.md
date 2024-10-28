# Account Management Page Documentation
## Overview
The `AccountManagement` page allows the user to change their username, password, and avatar.
## Features
* Show current Avatar and Username
* Buttons that bring up a prompt to change username, password, or avatar
## Usage
To use the `AccountManagement` page, import it into your main application file or any other files being used, to display the Account Management Page. Here is an example:
```jsx
import React from 'react'
import AccountManagement from './path/to/AccountManagement' //Adjust the path as necessary

function App () {
 return (
  <div>
   <AccountManagement />
  </div>
 )
}

export default App
```
# Functions
The `useEffect` function is a React function that runs when the page is opened up. It is used to get the user's username from the database to be displayed at the top of the page.

The `getUsername` and `getPassword` functions are used to get the user's username and password from the database.

For the change username, password, and avatar buttons, each have a `handleClick` and `handleClose` 
* For the `handleClick` functions, it is used to set the states for open/close for each prompt.
* For the `handleClose` functions, the user and password functions runs a fetch to change the information in the database for that user and then updates the stored username and password for this page.