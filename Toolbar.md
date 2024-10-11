# Toolbar Component Documentation

## Overview

The `Toolbar` component provides a vertical navigation bar with hover effects for each button. It uses React Router for navigation between different pages.

## Features

- Vertical layout with fixed positioning.
- Hover effects to highlight buttons.
- Responsive design suitable for various screen sizes.

## Linking Between Pages

### use the Link component (aka a button)
```jsx
import { Link } from "react-router-dom"
<Link
    to="page1"
    >
    Page1
</Link>
<Link
    to="page2"
    >
    Page2
</Link>```

### the router component that the Links interact with
```jsx
import { createBrowserRouter, RouterProvider, Outlet} from "react-router-dom";
import Page1 from "./Page1";
import Page2 from "./Page2";

const router = createBrowserRouter([
  { path: "page1", element: <Page1 /> },
  { path: "page2", element: <Page2 /> }
]);```


## Usage

To use the `Toolbar` component, import it into your main application file and include it in your JSX:

```jsx
import React from "react";
import Toolbar from "./path/to/Toolbar"; // Adjust the path as necessary

const App = () => {
  return (
    <div>
      <Toolbar />
      {/* Other components */}
    </div>
  );
};

export default App;```
