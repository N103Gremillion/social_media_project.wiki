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