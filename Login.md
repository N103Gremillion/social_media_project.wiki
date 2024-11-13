# Login Page Documentation
## Overview
The `Login` page is the starting page for our social media platform that allows users with a valid username and password to access their account and traverse the other pages on our site. If the user does not have an account, they can click the `SignUp` button that will link them to the sign up page and create an account.
## Features
* Form fields for entering the users email and password
* Submit button that changes to the main pages
* Link button to change to the Forgot Password page
* Link button to change to Sign up page
## Usage
To use the `Login` page, import it into your main application file or any other files being used to display the Login Page. Here is an example:
```jsx
import React from 'react'
import Login from './path/to/Login' //Adjust the path as necessary

function App () {
 return (
  <div>
   <Login />
  </div>
 )
}

export default App
```
## Functions
The `handleLogin` function is used to check if the text fields are filled in and if the email is in a correct email format. If these fields are not filled in correctly, then an error will show and let the user know. Then if all the information is there, it will check the database to see if there is an account that uses the same email and password. If an account is found then the user's ID will be stored for the other pages to access and the user will be sent to the main dashboard page, if no account exists then an error will be shown to the user.

