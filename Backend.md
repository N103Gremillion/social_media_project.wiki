# API Endpoints

### addUser
Adds essential user information.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | name, email, password  | user_id |

### checkForUser
Checks to see if the user with the given name and password exists and will return their id if so.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Get | userName, userPassword  | user_id |

### addProfilePicture
Adds the profile picture of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Post| userId, imagePath  | id |

### getProfilePicture
Retrieves the profile picture of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Get | userId  | image_file |

### changeUserName
Changes the name of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, newName  | success |

### getUsername
Retrieves the name of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Get | userId  | userName |

### changeUserPassword
Changes the password of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, newPassword  | success |

### sendEmail
Retrieves the profile picture of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Post | email, subject, text  | success |

### addGoal
Adds goal information. Each goal is associated with exactly one user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, goalName, goalDescription, goalStartDate, goalEndDate  | goal_id |

### editGoal
Edits gaol information.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| PUT | userId, goalId, goalName, goalDescription, goalStartDate, goalEndDate  | goal_id |


### getUserGoals
Retrieves all the goals of a single user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Get | userId  | name, description, start_date, end_date, current_progress |

### deleteGoal
Deletes a goal and its attached checkpoints.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| DELETE | userId, goalId | deleted |

### api/checkpoint
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | goalId, name, date  | checkpoint_id |

| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| PUT | id, name, date  | checkpoint_id |

| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| GET | userId, goalId  | [checkpoint] |

### api/posts
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| GET | offset, limit | [post]|

| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | goal_id, checkpoint_id, owner_id, title, content, author, date | checkpoint_id |

| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| PUT | postId, goal_id, checkpoint_id, owner_id, title, content, author, date | checkpoint_id |

| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| DELETE | postId | success |

### api/comments
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | postId, content, author | comments |

| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| GET | postId | comments |

### api/postsFromCheckpoint
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| GET | checkpointId | comments |

### api/goal
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| GET | goalId | goal |

### deleteCheckpoints
Deletes all checkpoints associated with a goal.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| DELETE  | goalId  | - |


### getCheckpoints
Deletes all checkpoints associated with a goal.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, goalId  | { id, name, description, date, completed }[] |

### incrementLikes
Increases the likes value of a goal by one.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | goalId  | message |

### decrementLikes
Decreases the likes value of a goal by one.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | goalId  | message |

### notifications
Fetches notifications data for user accessing page
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| GET | userId | notifications[] |

### notifications/:notificationId/accept
Accepts a request to follow notification and adds follower
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | notificationId  | - |

### notifications/:notificationId/reject
Rejects a request to follow notification
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | notifiactionId | - |

## Functions for follow system 
- GET /isFollowing

    Description: Checks if the current user is following another user.
    Endpoint: /isFollowing
    Method: GET
    Query Parameters:
        currentUserId (required): ID of the user performing the check.
        userIdToFollow (required): ID of the user to check if they are being followed.
    Response:
        Success (200): { isFollowing: boolean }
        Error (500): { error: string }

- POST /follow

    Description: Allows a user to follow another user.
    Endpoint: /follow
    Method: POST
    Body Parameters:
        followerId (required): ID of the user who wants to follow.
        userId (required): ID of the user to follow.
    Response:
        Success (201): { success: true }
        Error (400): { error: "User cannot follow themselves." }
        Error (409): { error: "Already following this user." }
        Error (500): { error: string }

- POST /unfollow

    Description: Allows a user to unfollow another user.
    Endpoint: /unfollow
    Method: POST
    Body Parameters:
        followerId (required): ID of the user who wants to unfollow.
        userId (required): ID of the user to be unfollowed.
    Response:
        Success (201): { success: true }
        Error (404): { error: "Follow relationship not found." }
        Error (500): { error: "Database error." }

- GET /followers

    Description: Retrieves the follower and following counts for a user.
    Endpoint: /followers
    Method: GET
    Query Parameters:
        userId (required): ID of the user for whom follower and following counts are retrieved.
    Response:
        Success (200): { followersCount: number, followingCount: number }
        Error (500): { error: string }

- GET /followerIds

    Description: Retrieves a list of user IDs that the specified user is following.
    Endpoint: /followerIds
    Method: GET
    Query Parameters:
        userId (required): ID of the user whose followees are retrieved.
    Response:
        Success (200): [{ user_id: number }]
        Error (500): { error: string }

- GET /followingInfo
Description: Retrieves profile information for users that a specified user is following.
    Endpoint: /followingInfo
    Method: GET
    Query Parameters:
        followingIds (required): List of IDs for users being followed.
    Response:
        Success (200): { followingInfo: [{ name: string, profilePicture: string }] }
        Error (500): { error: string }

- GET /api/postsOfFollowing

    Description: Retrieves posts from users the current user is following.
    Endpoint: /api/postsOfFollowing
    Method: GET
    Query Parameters:
        ids (required): Comma-separated list of user IDs whose posts should be fetched.
    Response:
        Success (200): [{ id, ownerId, goalId, checkpointId, title, content, author, date, imagePath, likes }]
        Error (500): { error: string }

- GET /user/:userId/followers

    Description: Retrieves a list of followers and following users for a specified user.
    Endpoint: /user/:userId/followers
    Method: GET
    Route Parameters:
        userId (required): ID of the user whose followers and following users are to be retrieved.
    Response:
        Success (200): { followers: [{ id, name, profilePicture }], following: [{ id, name, profilePicture }] }
        Error (500): { error: string }

## Functions for the Signup system
-POST /addUser
    Description: Creates a new account in the database with the given username, email, and password
    Endpoint: /addUser
    Method: POST
    Route Parameters:
        name (required): The username of the new account
        email (required): The email of the new account
        password (required): The password of the new account
    Response:
        Success (200): {id: results.insertId}
        Error (500): {error: error.message}

## Functions to check for existing users
- POST /checkForUser
    Description: Checks to see if the account for the email and password exists
    Endpoint: /checkForUser
    Method: POST
    Route Parameters:
        email (required): email of the user
        password: password of the user
    Response:
        Success (200): results
        Error (500): {error: error.message}
        Error (500): {error: "User not found"}

- POST /existingUsers
    Description: Checks to see if an account already exists with this email.
    Endpoint: /existingUsers
    Method: POST
    Route Parameters:
        email (required): email to check if an account already exists
    Response:
        Success (200): results
        Error (500): {error: error.message}
        Error (500): {error: "User already exists"

## Function to send emails
- POST /sendEmail
    Description: Sends emails to the given email address
    Endpoint: /sendEmail
    Method: POST
    Route Parameters:
        email (required): Email address to send emails to.
        subject (required): Text to put on the subject line of the email.
        text (required): Text that explains why the email was sent to them.
    Response:
        Success (200): "Success"
        Error (500): {error: error.message}

## Functions to change account information
-POST /changeUserName
    Description: Changes the accounts username in the database
    Endpoint: /changeUserName
    Method: POST
    Route Parameters:
        id (required): User's id to change a specific account
        userValue (required): The new username for the account
    Response:
        Success (200): {success: true}
        Error (500): {error: error.message}

-POST /changeUserPassword
    \t Description: Changes the accounts password in the database
    Endpoint: /changeUserPassword
    Method: POST
    Route Parameters:
        id (required): User's id to change a specific account
        userValue (required): The new password for the account
    Response:
        Success (200): {success: true}
        Error (500): {error: error.message}