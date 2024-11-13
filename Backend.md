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