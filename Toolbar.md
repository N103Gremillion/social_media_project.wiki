# Toolbar Component Documentation

## Overview

The `Toolbar` component provides a vertical navigation bar with hover effects for each button. It uses React Router for navigation between different pages.

## Features

- Vertical layout with fixed positioning.
- Hover effects to highlight buttons.
- Responsive design suitable for various screen sizes.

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

export default App;
