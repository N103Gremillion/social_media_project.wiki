# Post Component Documentation

## Overview

The `Post` component is a functional React component that displays a social media post. It includes the title, content, author information, and the date of the post, along with interactive "Like" and "Comment" buttons.

## Features

- Displays the title, content, author, and date of a post.
- Responsive styling for better presentation.
- Includes "Like" and "Comment" buttons with console logging for user interaction.

## Props

The `Post` component accepts the following props:

| Prop    | Type   | Description                                    |
|---------|--------|------------------------------------------------|
| `title` | `string` | The title of the post.                        |
| `content` | `string` | The main content of the post.                 |
| `author` | `string` | The name of the author of the post.           |
| `date`   | `string` | The date the post was created or published.   |

## Usage

To use the `Post` component, you need to import it into your main application file or any other component file where you want to display a post. Here’s how to do it:

```jsx
import React from 'react';
import Post from './path/to/Post'; // Adjust the path as necessary

const App = () => {
  return (
    <div>
      <Post 
        title="My First Post"
        content="This is the content of my first post."
        author="John Doe"
        date="October 10, 2024"
      />
      {/* Other components */}
    </div>
  );
};

export default App;
