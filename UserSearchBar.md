# UserSearchBar Component Documentation

## Overview

The SlideOutDiv component is a sidebar implemented with React and React-Bootstrap that allows users to search for other users and view their profiles. It fetches a list of users based on a search query and allows the user to select a profile to view additional details like follower and following counts.
Component Parts

### Imports
```typescript
import React, { useState } from 'react';
import { Offcanvas, Form, ListGroup, Image } from 'react-bootstrap';
import axios from "axios";
import AccountOverview from '../pages/AccountOverview';
import PersonIcon from "@mui/icons-material/Person";
```

.Imports axios for making API requests, React hooks (useState) for managing state, and Bootstrap components (Offcanvas, Form, ListGroup, Image) for UI layout. It also imports a custom AccountOverview component to display detailed information about a user.

### Interfaces
.SlideOutDivProps: Defines the props for the SlideOutDiv component.
```typescript
interface SlideOutDivProps {
    show: boolean;
    handleClose: () => void;
}
```
.User: Defines the structure for user data.
```typescript
interface User {
    name: string;
    profilePictureUrl: string;
    id: number;
}
```
.UserFollowers: Represents the follower and following counts for a user.
```typescript
interface UserFollowers {
    followers: number;
    following: number;
}
```
###State Variables
.users: Holds the list of users fetched from the backend based on the search query.
```typescript
const [users, setUsers] = useState<User[]>([]);
```
.selectedUser: Tracks the user selected from the list of users.
```typescript
const [selectedUser, setSelectedUser] = useState<User | null>(null);
```
.selectedUserFollowers: Stores the follower and following counts for the selected user.
```typescript
const [selectedUserFollowers, setSelectedUserFollowers] = useState<UserFollowers | null>(null);
```
.hoveredUserId: Tracks the user ID of the user being hovered over in the list.
```typescript
const [hoveredUserId, setHoveredUserId] = useState<number | null>(null);
```
.BASE_URL: Base URL for API requests to interact with the backend.
```typescript
const BASE_URL: string = 'http://localhost:4000/';
```
###Functions
.fetchUsersWithSubstring: Fetches users whose names match the given substring (search query).
```typescript
const fetchUsersWithSubstring = async (curTextInput: string): Promise<void>;
```
.fetchUserFollowers: Fetches the follower and following counts for a specific user based on their ID.
```typescript
const fetchUserFollowers = async (userId: number): Promise<void>;
```
.handleInputChange: Handles the change event for the search input field and triggers the user search.
```typescript
const handleInputChange = (event: React.ChangeEvent<HTMLInputElement>): void;
```
.handleNamePressed: Handles the event when a user name is clicked in the list. It fetches the selected user's details and followers.
```typescript
const handleNamePressed = (user: User): void;
```

###JSX Rendering
.Offcanvas Sidebar: The sidebar allows the user to search for other users. It shows a list of users that match the search query. Each user can be selected to view more information.
```typescript
<Offcanvas show={show} onHide={handleClose} placement="end">
```
.User List: Displays a list of users fetched based on the search query. It highlights the user currently being hovered over and triggers handleNamePressed when clicked.
```typescript
<ListGroup>
    {users.map((user) => (
        <ListGroup.Item key={user.id} onClick={() => handleNamePressed(user)} onMouseEnter={() => setHoveredUserId(user.id)} onMouseLeave={() => setHoveredUserId(null)}>
            {/* User Display */}
        </ListGroup.Item>
    ))}
</ListGroup>
```
.Account Overview Modal: If a user is selected, the AccountOverview component is displayed with the selected user's information and their follower/following counts.
```typescript
    {selectedUser && (
        <AccountOverview userInfo={selectedUser} userFollowerCount={selectedUserFollowers ? selectedUserFollowers.followers : 0} userFollowingCount={selectedUserFollowers ? selectedUserFollowers.following : 0} show={!!selectedUser} handleClose={() => setSelectedUser(null)} />
    )}
```

## Key Features

    . User Search: Allows searching for users by name using a substring query.
    . User Selection: Clicking on a user shows additional information in the AccountOverview component.
    . Hover Effects: Changes the background color of a list item when hovering over a user.
    . API Integration: Fetches users and their follower data via Axios from a backend API.
    . Responsive Sidebar: Uses React-Bootstrap's Offcanvas to create a sliding sidebar for a smooth user experience.