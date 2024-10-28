# Sign Up Page Documentation
## Overview
The `SignUp` page is allows the user to create an account using their username, email, and password. It also allows the user to go back to the Login page.
## Features
* Form fields for entering a username, email, and password
* Submit button that creates a user using the given username, email, and password
* Link button to change to the login page
## Usage
to use the `SignUp` page, import it into your main application file or any other files being used, to display the Sign up Page. Here is an example:
```jsx
import React from 'react'
import Login from './path/to/SignUp' //Adjust the path as necessary

function App () {
 return (
  <div>
   <SignUp />
  </div>
 )
}

export default App
```
## Functions
The `handleSignUp` function is used to check if the text fields are filled in and if the email is in a correct email format. If these fields are not filled in correctly, then an error will show and let the user know. Then if all the information is there, it will check the database to see if there is an account that is already using that email. If an account already exists then the user will be shown an error letting them know. If no account already exists then the user's account will be created, the account's ID will be stored, and the user will be sent to the main dashboard.