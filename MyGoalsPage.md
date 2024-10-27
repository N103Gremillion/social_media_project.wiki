# Overview
The _MyGoalsPage_ component is designed to dispaly a list of goals created by the user. It fetches goals from a backend API and presents them in a user-friendly format. If no goals exist, it provides a prompt encouraging users to create new goals.

## Purpose
* **Display User Goals:** The primary function is to fetch and display goals associated with a specific user.
* **Interactive Goal Management:** Users can remove goals directly from this page. 
* **Encouragement for Goal Creation:** If the user has no gaols, the page prompts them to create new ones. 

## Key Features
* **API Integration:** Fetches goals from the server based on the userId. 
* **Dynamic Rendering:** Renders goal cards or a message prompting the creation of new goals based on the retrieved data. 
* **Hover Effects:** Provides visual feedback when users hover over the link to create a new goal. 

## Integration with Goal Component
The Goal component is responsible for rendering individual goal cards. It accepts props such as:
* id: Unique identifier for the goal.
* name: Title of the goal. 
* description: Detailed information about the goal. 
* startDate and endDate: Dates indicating the timeline of the goal. 
* userId: The idnentifier for the user who created the goal. 