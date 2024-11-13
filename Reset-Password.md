# Reset Password Page Documentation
## Overview
The `Reset Password` page allows the user to reset their password.
## Features
* Two form fields asking for a new password
* Submit button that changes the users current password to the new password
## Usage
To use the `Reset Password` page, import it into your main application file or any other files being used to display reset password page. Here is an example:
```jsx
import React from 'react'
import Reset from './path/to/ResetPassword' //Adjust the path as necessary

function App () {
 return (
  <div>
   <Reset />
  </div>
 )
}

export default App
```
## Functions
The `handleReset` function is used to change the user's password and to send them back to the login page once it is changed.