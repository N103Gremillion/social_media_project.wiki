# Forgot Password Page Documentation
## Overview
The `Forgot Password` page sends the user a verification code to their email for their account that they forgot the password for. It also allows the user to go to the Login or Sign Up page. If 
## Features
* A form field for entering a email
* Prompt to submit verification code
## Usage
To use the `Forgot Password` page, import it into your main application file or any other files being used to display the forgot password page. Here is an example:
```jsx
import React from 'react'
import Forgot from './path/to/ForgotPassword' //Adjust the path as necessary

function App () {
 return (
  <div>
   <Forgot />
  </div>
 )
}

export default App
```
## Functions
The `handleRequest` function is used to check if the email text field is filled and if the email is in a correct email format. If the field is not filled in correctly, then an error will show and let the user know. Then if the email is there, it will check the database to see if there is an account with that email. If no account exists with that email then the user will be shown an error letting them know. If an account exists then an email is sent to that email with a verification code and a prompt is shown asking the user to verify their email.