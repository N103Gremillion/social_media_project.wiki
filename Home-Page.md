Home Component Documentation
Overview

The Home component is a central part of a social media-themed application. It displays a feed of posts from users that the current user is following, along with follower information and user interactions, such as viewing a follower’s profile and liking posts.
Table of Contents

    [Component Structure](https://github.com/N103Gremillion/Social_Media_Project/wiki/_new#component-structure)
    [Interfaces](https://github.com/N103Gremillion/Social_Media_Project/wiki/_new#interfaces)
    [State Variables](https://github.com/N103Gremillion/Social_Media_Project/wiki/_new#state-variables)
    [Functions](https://github.com/N103Gremillion/Social_Media_Project/wiki/_new#functions)
    [Component Rendering](https://github.com/N103Gremillion/Social_Media_Project/wiki/_new#component-rendering)

Component Structure
Import Statements

The component imports React and various libraries for state management, data fetching, and UI components:

    React: for core component functionality
    Axios: for HTTP requests
    React-Bootstrap: for styled image components
    Material-UI (MUI): for icons
    Custom Components: ImageModal for image display and AccountOverview for displaying follower information

Interfaces
users

Defines the structure for follower information:

interface users {
  name: string;
  profilePictureUrl: string;
  id: number;
}

UserFollowers

Stores the count of followers and following for a user:

interface UserFollowers {
  followers: number;
  following: number;
}

ImageData

Defines the structure of a post, including metadata:

interface ImageData {
  id: number;
  title: string;
  content: string;
  author: string;
  date: string;
  imagePath: string;
  likes: number;
  visibilityStatus: string;
}

State Variables
Followers State

    followersInfo: Stores details of users the current user follows.
    followingIds: An array storing the IDs of followed users.

Posts State

    posts: Holds data of posts from users the current user follows.

Selection State

    selectedUser: Stores information about the clicked user.
    selectedUserFollower: Stores the follower/following count for selectedUser.
    selectedImage: Stores data of the clicked image post for modal display.

Constants

    BASE_URL: Base URL for API requests.
    id: Current user’s ID from sessionStorage.
Functions
fetchFollowersIds

Fetches the IDs of users the current user is following.

const fetchFollowersIds = async () => { /* ... */ }

fetchFollowingInfo

Retrieves and formats detailed information on followed users.

const fetchFollowingInfo = async () => { /* ... */ }

fetchUserFollowers

Fetches follower and following count for a selected user.

const fetchUserFollowers = async (userId: number) => { /* ... */ }

fetchFollowingPosts

Retrieves posts from users the current user follows.

const fetchFollowingPosts = async (followIds: number[]) => { /* ... */ }

handleFollowerClick

Sets the selected user and fetches their follower/following count.

const handleFollowerClick = (user: users) => { /* ... */ }

openModal & closeModal

Controls the display state of the image modal.

const openModal = (image: ImageData) => { /* ... */ }
const closeModal = () => { /* ... */ }