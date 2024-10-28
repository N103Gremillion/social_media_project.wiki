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

### changeUserPassword
Changes the password of a user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, newPassword  | success |

### addGoal
Adds goal information. Each goal is associated with exactly one user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, goalName, goalDescription, goalStartDate, goalEndDate  | goal_id |

### getUserGoals
Retrieves all the goals of a single user.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| Get | userId  | name, description, start_date, end_date, current_progress |

### deleteGoal
Deletes a goal and its attached checkpoints.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | userId, goalId | deleted |

### addCheckpoint
Adds checkpoint information. Each goal may have multiple checkpoints, and a checkpoint will be associated with exactly one goal.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | goalId, name, date  | checkpoint_id |

### deleteCheckpoints
Deletes all checkpoints associated with a goal.
| Type  | Parameters  | Returns |
| ------------- | ------------- | ------------- |
| POST  | goalId  | - |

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


# Table Attributes

### users
| Field | Type |
| ------------- | ------------- |
| id       | int          | 
| name     | varchar(100) | 
| email    | varchar(100) |
| password | varchar(255) |

### goals
| Field | Type |
| ------------- | ------------- |
| id       | int          | 
| name     | varchar(100) | 
| description | text |
| start_date | date |
| end_date | date |
| current_progress | float |

### checkpoints
| Field | Type |
| ------------- | ------------- |
| id       | int          | 
| name     | varchar(100) | 
| description | text |
| date | date |
| completed | int |

### user_goals
| Field | Type |
| ------------- | ------------- |
| user_id | int |
| goal_id | int |

### goal_checkpoints
| Field | Type |
| ------------- | ------------- |
| goal_id | int |
| checkpoint_id | int |

### user_images
| Field | Type |
| ------------- | ------------- |
| id | int |
| user_id | int |
| image_path | varchar(255) |