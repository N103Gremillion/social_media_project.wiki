MainFeedPage Component Documentation
Overview

The MainFeedPage component provides the main functionality for displaying, adding, and managing posts in the feed. It features asynchronous data fetching, controlled input fields, and form handling, with integrated image upload support.
Table of Contents

    [Component Structure](https://github.com/N103Gremillion/Social_Media_Project/wiki/MainFeed/_edit#component-structure)
    [Types](https://github.com/N103Gremillion/Social_Media_Project/wiki/MainFeed/_edit#types)
    [State Variables](https://github.com/N103Gremillion/Social_Media_Project/wiki/MainFeed/_edit#state-variables)
    [Functions](https://github.com/N103Gremillion/Social_Media_Project/wiki/MainFeed/_edit#functions)
    [Styles](https://github.com/N103Gremillion/Social_Media_Project/wiki/MainFeed/_edit#styles)
    [How to Use](https://github.com/N103Gremillion/Social_Media_Project/wiki/MainFeed/_edit#how-to-use)

Component Structure

The MainFeedPage component is a React Functional Component (React.FC) that utilizes TypeScript for type checking and React hooks like useState and useEffect to manage its internal state. It interacts with a backend API to fetch and submit post data.

typescript

const MainFeedPage : React.FC = () => { ... }

Dependencies

    React: Core functionality for building UI.
    axios: For handling HTTP requests.
    FormData: To handle form submissions with files (for image upload).
    Post: A child component that represents an individual post (imported from ./Post).

Types
PostType

Defines the structure of a post, with properties such as title, content, author, date, image path, and likes.

typescript

type PostType = {
  title: string;
  content: string;
  author: string;
  date: string;
  imagePath: string;
  likes: number;
};

State Variables
State Hooks

    isPostPromptOpen: Controls the visibility of the "Add Post" prompt.
    isReqestInProgress: Indicates if a request is currently in progress.
    author, date, title, content: Stores input data for the post form.
    imagePath, imageFile: Used to preview and store selected image file data.
    likes: Default likes count (initialized to 0).
    posts: Holds the list of posts fetched from the backend.

API URL

    BASE_URL: Base URL for the backend API (default: http://localhost:4000/).

Functions
fetchPosts

Fetches existing posts from the backend and updates the posts state.

typescript

const fetchPosts = async () => { ... }

openPromptForPost and closePromptForPost

    openPromptForPost: Opens the post creation prompt.
    closePromptForPost: Closes the prompt and resets form fields.

Input Handlers

    handlePostNameChange, handlePostDateChange, handlePostTitleChange: Handle changes in the title, author, and date input fields.
    handlePostMainTextChange: Manages changes in the main text area for content (limits input to 50 lines).
    handleImageChange: Previews and stores an image file for upload.

submitPost

Sends the new post data to the backend. If successful, the new post is added to posts.
Styles
Component Styles

Inline styles used in the component:

    mainDivStyle: Main container styling, centers content and applies background.
    addPostButtonStyle: Styles for the "+ Post" button.
    postPromptOverlayStyle: Styles the "Add Post" overlay.

How to Use
Prerequisites

    Make sure the backend API is running and accessible at BASE_URL.
    Import the MainFeedPage component and place it within your app as needed.

Add a New Post

    Click the "+ Post" button.
    Fill in the title, author, date, content, and optionally upload an image.
    Click "Submit Post" to save it.

This documentation provides essential information for maintaining and using the MainFeedPage component effectively. Each section can be expanded with more details on request.