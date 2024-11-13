#AccountOverview Component Documentation 

## Overview
The AccountOverview component displays a user's profile and their posts in a modal. It allows interactions like following and messaging the user and includes an image modal to view individual posts. The component uses TypeScript for type safety and integrates with Axios for data fetching.

## Component Parts

### 1.) Imports

```typescript
import 'bootstrap/dist/css/bootstrap.min.css';
import '../components/styles/explore.css';
import ImageModal from '../components/ImageModal';
import { useState, useEffect } from 'react';
import { Modal, Button, Image } from 'react-bootstrap';
import axios from 'axios';
import PersonIcon from "@mui/icons-material/Person";
import { FollowButton, MessageButton } from '../components/overviewButtons';
```
.Imports axios for API requests, React hooks (useState and useEffect), Bootstrap components for styling, and custom components (ImageModal, FollowButton, MessageButton) for functionality.

### 2.) Interfaces

.UserInfo: Structure for user data.

```typescript
interface UserInfo {
    name: string;
    profilePictureUrl: string;
    id: number;
}
```
.AccountOverviewProps: Defines the expected props for the AccountOverview component.
```typescript
interface AccountOverviewProps {
    userInfo: UserInfo; 
    userFollowerCount: number;
    userFollowingCount: number;
    show: boolean; 
    handleClose: () => void;
}
```
.ImageData: Structure for each post's data.

```typescript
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
```

### 3.) State Variables

.posts: Holds an array of user posts.

```typescript
const [posts, setPosts] = useState<ImageData[]>([]);
```
.selectedImage: Tracks the currently selected image for the image modal.

```typescript
const [selectedImage, setSelectedImage] = useState<ImageData | null>(null);
```

### 4.)Base URL

.BASE_URL: The base URL used for making API requests to fetch user posts.

```typescript
const BASE_URL: string = 'http://localhost:4000/';
```

### 5.)Functions

.fetchUsersPosts: Fetches all posts from the backend for the given user.

```typescript
const fetchUsersPosts = async (): Promise<void>;
```
.openModal: Opens the image modal and sets the selected image.
.closeModal: Closes the image modal by resetting the selected image.

```typescript
const openModal = (image: ImageData): void;
const closeModal = (): void;
```

### 6.)Effect Hook
.useEffect: Calls fetchUsersPosts when the component mounts to load user posts.
```typescript
useEffect(() => void fetchUsersPosts(), []);
```