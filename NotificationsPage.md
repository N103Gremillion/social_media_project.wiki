# Overview
The NotificationsPage component is a React functional component that displays a list of notifications for a user. Each notification informs the user about social interactions such as likes on their posts or incoming follow requests. The component uses a REST API to fetch, display, and update notification data, allowing users to accept or reject follow requests directly from the page.

# Features
* Fetches and displays notifications relevant to the logged-in user, including the sender’s profile picture, name, and notification type.
* Provides actionable buttons for accepting or rejecting follow requests.
* Handles errors and displays a message if notifications cannot be loaded.
* Ensures a responsive and styled layout using Bootstrap and React icons for user profile placeholders.
# State
The component manages two pieces of state:
* notifications (array of Notification objects): Stores the list of notifications retrieved from the API.
* error (string or null): Stores error messages in case of API request failures.

# API Endpoints
The component interacts with the following endpoints:

* **GET** /notifications?userId=<userId>: Retrieves notifications for the user.
* **POST**/notifications/<notificationId>/accept: Accepts a follow request notification.
* **POST**/notifications/<notificationId>/reject: Rejects a follow request notification.

# Props
The NotificationsPage component does not accept any props.

# Notification Interface
``` typescript
 interface Notification {
    id: number;
    reciever_id: number;
    sender_id: number;
    type: 'like' | 'follow_request';
    post_id?: number; 
    created_at: string;
    senderName: string;
    senderProfilePicture: string | 'Person2Icon';
} 
```



Usage
To use NotificationsPage, import it into your application where you need to display user notifications:

``` typescript
import React from 'react';
import NotificationsPage from './path/to/NotificationsPage';

const App = () => {
  return (
    <div>
      <NotificationsPage />
    </div>
  );
};
export default App; 
```
# Function Descriptions
* fetchNotifications: An async function that fetches notifications for the logged-in user. If successful, it updates the notifications state; if there’s an error, it sets an error message.
* acceptFollowRequest(notificationId: number): Sends a POST request to accept a follow request and removes the accepted notification from the list.
* rejectFollowRequest(notificationId: number): Sends a POST request to reject a follow request and removes the rejected notification from the list.

# Layout and Styling
The component leverages Bootstrap's grid layout (Container, Row, Col) to structure the page, ensuring responsiveness and mobile compatibility. The layout uses a dark color scheme to enhance the appearance, with customizable button styles (success and danger) for accepting or rejecting follow requests.

# Example Notification Display
Each notification card contains:

* Sender’s Profile Picture: Displays a profile image if available; otherwise, shows a default icon.
* Sender’s Name and Timestamp: Displays the sender’s name and the date/time of the notification.
* Notification Type:
* Like: Shows “Liked your post” if the notification type is a like.
* Follow Request: Shows “Sent you a follow request” with Accept and Deny buttons for follow requests.