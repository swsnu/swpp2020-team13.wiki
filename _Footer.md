# Requirements and specifications

# Abstract

*Goaling Ball* is a goal manager service that helps people to achieve long-term goals. To prevent them from fading away as daydreams, it should first be translated into real-life plans. That’s why we first make the users split the big objectives into small solid tasks. They will be able to view what steps they should take next, and strike them out as they make progress.

Still, they can easily lose their enthusiasm: giving life to the goal is one thing, and keeping it alive is another. We will provide a detailed analysis of how people are keeping up with their plans, let them browse their past goal histories to gain confidence, and compare their performance to other users who share similar goals.

The obstacles to achieving goals are not just a simple lack of motivation. We aim to provide the means to improve their plans and strategies. Relying on random ideas or trial-and-error is painful and tiresome, and users can be easily left clueless. By exploring others’ goals and tasks, users can learn how successful plans are made, and gain inspiration on something new to try out for their own enhancement.

# Customer

The *Goaling Ball's* target customers are high achievers, who are passionate about self-improvement and productivity. We have set hypotheses on their needs and pain points, each addressed by the features of the *Goaling Ball.*

### Needs

1. They gain pleasure from their past achievements and they are enthusiastic to achieve more in the future.
2. Some people love to keep journals. They want to document their daily lives and look back to their past records.
3. They are driven to explore new challenges and want to get insights on their next steps.
4. They want to find a community of people with similar goals, and feel that they are making progress together

### Pain Points

1. Lack of integration - Data is spread and not in one place
2. Weak archiving system of past achievements - lacks visualization and organization
3. Lack of data visualization - They have no clear idea about their progress
4. Lack of guidance and inspiration - They have little idea on what to do next.
5. Not user-friendly UI - Inconvenience, bad user experiences

# Competitive Landscape
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c27b3852-c117-49a2-8d91-30944ffa8196/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201217T133335Z&X-Amz-Expires=86400&X-Amz-Signature=b9cb51e5d1d9df9b5fcf0097432c2fde902d5a183cd0a505e85e255e54c5db45&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

The existing services could be roughly classified into two groups. 

1) The scheduler, which focuses on managing tasks and schedules. *Todoist* and *Timeblocks* are a more classic form which takes the role of the traditional planners. These simple to-do lists have evolved to include photo recording features, but still view each items as separate tasks instead of organizing them under goals. *Moleskine Journey* is closer to a diary rather than a planner, and provide a more aesthetic experience with the entries. However, it is relatively weaker with the task managing itself. All of them lack any guidance or inspiration, and it is entirely up to the user to come up with any plans.

2) The course provider, which focuses on giving guidance on how to reach certain goals. These are rather uncommon, and they choose to target the people more passionate about self-improvement. Fabulous is more straightforward, which suggests programs that consist of reading materials and small tasks all set in an already established schedule. *Remente* assures more freedom on creating goals and plans, but still have restrictions and inconveniences with the planning features. Both of them do not provide enough system to keep records apart from simple did and did-nots.

# Glossary

- Goal: A **goal** is a large, often long-term objective set by a user, which will contain related tasks and a due date. This goal will be the basic unit to evaluate the user's achievements.
- Task: A **task** is a specific job to be executed in order to achieve a given goal. A task is attached to one and only one goal. A set of tasks comprise a goal. A task can be one-time or recurrent. A task has a due date.
- Tag: A **tag** is set by a user when the user adds a goal. It is a user-customized one-word description of a goal, and allows the user to organize and search goals in his or her own sense.
- Category: A **category** is used to classify user-specific tags on the backend.

# User Stories

### Feature 1

- Title: Set/drop/edit goals & Add daily tasks
- Actor: User
- Precondition:
    - The user has to be registered and logged in.
- Trigger:
    - User clicks on the “Add Goal” button
    - User clicks on the “Add Task” button
    - User clicks on the “Edit Goal” button
    - User clicks on the “Delete Goal” button
- Scenario:
    - The **main page** contains:
        - A calendar
        - List of user goals
        - Sub-list of user tasks corresponding to each goal
        - **Add-goal** button to add goals
        - **Add-task** button on each goals
        - **Edit-goal** button to edit goals
        - **Delete-goal** button to delete goals
    - The **create-goal page** contains:
        - Text input on **goal-name**
        - Text input on **goal-time-duration**
        - Text input on **goal-tag**
        - **Confirm-goal** button
    - The **edit-goal** page contains:
        - Text input on **goal-name**
        - Text input on **goal-time-duration**
        - Text input on **goal-tag**
        - **Confirm-goal** button
    - The **create-task popup** contains:
        - Text input on **task-name**
        - Date input on **task-time-recursion**
        - Number input on **task-importance**
        - **Confirm-task** button
    - WHEN the user clicks on **add-goal** button, THEN the user is redirected to **create-goal** page.
    - WHEN the user clicks **confirm-goal** button, THEN the user is redirected to main page. The main page contains the newly added goal.
    - WHEN the user clicks add-task button, THEN the user sees create-task popup.
    - WHEN the user puts **task-name**, **task-time-recursion**, **task-importance** input and clicks on the **confirm-task** button, THEN the user is redirected to main-page with the newly added task.
    - WHEN the user clicks **delete-goal** button, THEN the goal is gone with a confirm message of "When goal is deleted, all the data would be gone. Is it OK?"
    - WHEN the user clicks **edit-goal** button, THEN the user is redirected to edit-goal page.

- Exceptional Case:
    1. WHEN user clicks confirm button in **create-goal** page without putting any texts, THEN an alert message pops up
    2. WHEN user goes back without clicking on the confirm button in **create-goal** page, THEN an alert message pops up
- Acceptance Test:

```
Feature: View calendar and Today’s goals
Scenario:
	Given the user is on the initial(login) page.
	User signs up or logs in the system.
	User can see the main page.

Feature: Add goals
Scenario:
	Given the user is on main page.
	When the user clicks on the Add Goals button
	Then the user should see “Your goal has been added”  and the goal should be added successfully

Feature: Edit goals
Scenario:
	Given the user is on main page.
	When the user clicks on the Edit Goals button
	Then the user should see the details of each goals and has to be able to edit or add the contents

Feature: Delete goals
Scenario:
	Given the user is on main page.
	When the user clicks on the Delete Goals button
	Then the user should see “Your goal has been successfully deleted”  and the goal should be deleted from the list

```

### Feature 2

- Title: Record and edit accomplishments
- Actor: User
- Scenario:
    1. The **accomplishment detail page** contains:

        ![Requirements%20and%20specification%20edc0b919fc99419dbbeb5877ad91c644/Untitled.png](Requirements%20and%20specification%20edc0b919fc99419dbbeb5877ad91c644/Untitled.png)

        1. Visual image of **task-importance**
        2. Visual image of **task-accomplishment percentage** slidebar
        3. **Text-accomplishment** description on the accomplishment
        4. Posted **accomplishment-related photo** related to the accomplishment
        5. **Edit-task** button to move on to the edit page
        6. **Delete-task** button to delete the task
    2. The **accomplishment edit page** contains:
        1. Edit **task-importance** sildebar
        2. Edit **task-accomplishmet** percentage sildebar
        3. Fill in **accomplishment-description**
        4. Upload **accomplishment-related photo**
        5. **Confirm-button**
    3. WHEN the user moves the **task-accomplishment percentage** slidebar for the first time, THEN edit page appears to fill in descriptions.
    4. WHEN the user press the **edit-task** button of detail page, THEN the user moves on to the **accomplishment edit page.**
    5. WHEN the user press the **confirm** button on edit page, THEN the user is redirected to the **accomplishment detail page.**

- Exceptional Case:
    1. WHEN the user does not upload photo, THEN the area should be left blank with a message "upload photo"
    2. WHEN the user does not upload text, THEN the area should have a message "write about your accomplishments"
    3. WHEN user goes back without clicking the confirm button in edit page, THEN an alert message pops up.

- Acceptance test:

```
Feature: Record and edit accomplishments
	As a user
	I want to record my accomplishments on my tasks

Background:
	Given the user clicked the task title in main page
	The task importance was already set to 4 out of 5.
	No information for accomplishment percentage, text descriptions, and photos

Scenario:
	WHEN the user moves the sildebar to set accomplishment percentage
	THEN record accomplishment edit page appears
	AND there is task importance
	AND there is accomplishment percentage slidebar
	AND there is text area to fill in descriptions
	AND there is button to upload photo

Scenario:
	WHEN the user presses confirm button in edit page
	THEN the user is redirected to accomplishment detail page
	AND the detail page render user input on edit page

Scenario:
	WHEN the user presses edit button in detail page
	THEN the user is redirected to accomplishment edit page
	AND the edit page contains previous information

Scenario:
	WHEN the user is in edit page and goes back without confirm
	THEN an alert message pops up
	AND the user can either stay or go back without saving changes

```

### Feature 3

- Title: Provide visual dashboard showing progress of achievements
- Actor: User
- Precondition:
    - The user has to be registered and logged in.
    - The user has set some goals and recorded achievements
- Trigger:
    - User clicks on the Dashboard button which is on the right side of main page.
- Scenario:
    - The **dashboard page** contains:
        - **Current-goal-tab** to show progress of current goals
        - **History-tab** to view a collection of past goals
    - The **current-goal** dashboard contains:
        - Visualization of of average-accomplishments, max-accomplishments, and recent-accomplishments
        - Graphs of daily accomplishments for recent n days. (n=30 or 60)
        - List of **goal-cards**
    - The **goal-cards** contains:
        - Goal-title
        - Goal-duration
        - Goal-average-accomplishment which is goal-specific
    - The **goal-detail-dashboard** contains:
        - Visualization of of average-accomplishments, max-accomplishments, and recent-accomplishments
        - Graphs of daily accomplishments for recent n days. (n=30 or 60)
        - List of **tasks-panels** with task-title, task-recurrent-icon
        - **Toggle-recurrent-button** to show only-recurrent-tasks
        - Visualization of task accomplishment in a daily basis (similar to GitHub contributions vis.)
        - (When task-panel clicked) task-details of the selected task
    - The **history-dashboard** contains:
        - Input to **search-goals-by-time**
        - Input to **search-goals-by-name**
        - Input to **search-goals-by-tags**
        - **Sort-goals dropdown** (by time, and accomplishment percentage)
        - List of **goal-cards**
    - WHEN the user enters the dashboard page, THEN the **current-goal-tab** is selected as default, AND render **current-goal dashboard**
    - WHEN the user clicks **history-goal-tab**, THEN the **history-dashboard** is rendered.
    - WHEN the user clicks goal-cards on the **current-goal dashboard**, THEN the user is redirected into **goal-detail-dashboard** page.
    - WHEN the user clicks task-panel in **goal-detail-dashboard** page, THEN the user can see daily-basis visualization as well as task-details.
    - WHEN the user puts input in **search-goals-by-time**, **search-goals-by-name**, or **search-goals-by-tags,** THEN user can see goal-cards corresponding to the input.
    - WHEN the user selects in **sort-goals dropdown**, THEN user can see sorted **goal-card**s corresponding to the selection.
    - WHEN the user clicks the **goal-card**s in the **history-dashboard**, THEN the user is redirected into **goal-detail-dashboard** page.
- Exception Case:
    - WHEN there is no current goals, THEN the area should have  a message "There is no goals yet"
    - WHEN the current goals have duration less than 7 days, THEN the whole data is processed in the recent-accomplishments.
- Acceptance Test:

```markdown
Feature: View current state
Scenario:
	Given the user is on Dashboard page.
	When user scrolls down the page, he can see the goal cards.

Feature: Search for past goals
Scenario:
	Given the user is on Dashboard page.
	When user clicks on the History tab, user can see the goal cards of past,
	When user search for a specific goal, he can see the goal card.
	When user sorts the goals, then he should get the list of goal cards which are sorted correctly.
```

### Feature 4

- Title: Search and explore other goals
- Actors: User
- Scenario:
    1. The explore page contains:
        1. Text input to search goal: **search-goal-input**
        2. Goal-recommendation  page
            1. List of **categories** by buttons
            2. **Goal-card**s relevant to the clicked classification button
        3. (when search goal input) **Search-goal** page
            1. **Similar-search-keyword**s **recommended by ML algorithm**
            2. **Goal-cards** corresponding to the search-input
    2. The **goal-card** component contains:
        1. Text of **goal-name**
        2. User name and profile picture who posted the goal ("Owner")
        3. Visualized **accomplishment percentage**
        4. **Time duration** of the goal
        5. **User-labeled-tag** of the goal
        6. **Selected-goal-tasks** of the selected goal: the top two
        7. **View-all** button to be redirected to **goal-specific-dashboard**
    3. WHEN user puts someting in search-goal-input, THEN search-goal page is rendered.
    4. WHEN user clicks one of the **categories**, THEN goals with tags relevant the **category** is rendered on the explore page. **The rendered goals are user-dependent: recommended by ML algorithm.**
    5. WHEN user clicks on **view-all** button in **goal-card**, THEN the user moves to the **goal-specific-dashboard** page.
    6. WHEN user enters tags on search text input, THEN goals with the same/similar tag should appear to the user. 
    7. WHEN user clicks owner profile in goal cards, THEN the user is redirected to the full owner profile page.
- Exceptional Case:
    1. WHEN the user did not select **categories** yet, THEN it is set to the first one as a default.
    2. WHEN user enters tags on search text input and there are no corresponding goals, THEN a default page with message "no goals found" would be rendered.
    3. WHEN there are no goals under certain categories, a default page with no goal cards will be rendered.
    4. WHEN the user does not have any goals under the selected category for the ML algorithm to refer to, THEN goals would render default goal cards.

Acceptance Test:

```
Feature: Search and explore other goals
	As a user
	I want to navigate goals of other users

Background: 
	The user can access explore page on any other pages by clicking "explore" icon

Scenario:
	WHEN the user moves to explore page
	THEN list of classification buttons appear
	Then first classification button is set as selected for default
	Then goals under the selected classification is rendered
	
Scenario:
	When the user selects certain classification button
	Then goals under the classification is rendered
	And the goals rendered are selected by ML recommendation algorithm
	And the goals have information of 'goal title'
	And the goals have information of 'owner'
	And the goals have information of 'accomplishment percentage'
	And the goals have information of 'time duration'

Scenario:
	When the user clicks the goal
	Then the goal is extended to render a list of tasks

Scenario:
	When the user clicks the owner name
	Then the user is redirected to the owner profile page

Scenario:
	When the user enter tags in search
	Then goals with the entered tag should appear
	And the goals rendered are selected by ML recommendation algorithm
	And the goals have information of 'goal title'
	And the goals have information of 'owner'
	And the goals have information of 'accomplishment percentage'
	And the goals have information of 'time duration'

Scenario:
	When the enter tags in search
	And there are no goals corresponding to the tag
	Then no goals would be rendered
	And a message of "no goals found" would be rendered

Scenario:
	When the user selects a certain classification button
	And there are no goals corresponding to the classification
	Then no goals would be rendered
	And a message of "no goals on the topic yet!" would be rendered

Scenario:
	When the user selects a certain category button
	And the user do not have any goals under the classification
	Then goals under the classification is rendered
	And the goals rendered are selected by default
	And the goals have information of 'goal title'
	And the goals have information of 'owner'
	And the goals have information of 'accomplishment percentage'
	And the goals have information of 'time duration'

```

### Feature 5

- Title: Manage user profile
- Actor: User
- Precondition: The user signed up and is logged in.
- Trigger: The user clicks on the profile button.
- Scenario:
    - The **user-profile page** contains:
        - **Edit-profile** button
        - Photo of **user-profile** (optional)
        - **User-name** (required)
        - Text on user-info: **user-contact** and **user-biography** (optional)
        - Visualization of tags and statistics (If the user has any goals)
        - **Simple-goal-history** (If the user has any goals)
    - The **user-profile-edit mode** contains:
        - Upload photo of user-profile
        - Edit **user-name**
        - Edit text on user-info: **user-contact** and **user-biography**
        - **Confirm-edit** button
    - WHEN the user click on the **edit-profile** button, THEN the user enter the **user-profile-edit mode.**
    - WHEN the user enter **user-profile-edit mode**, THEN the user can edit user information including photos.
    - WHEN the user click **confirm-edit** button, THEN the user will be redirected to user-profile page without any alert.
    - WHEN the user is in **user-profile page**, THEN the user will be able to see what tags they have used the most with graphs and diagrams.
    - The **simple-goal-history** is a simplified version of what they can see on the **goal-detail-dashboard**.
    - WHEN they click on a goal from the **simple-goal-history**, THEN they will be navigated to the corresponding goal detail page in the **goal-detail-dashboard**.
- Exceptions:
    - WHEN there is no goals to visualize, THEN render "Add goals and tasks!"
    - WHEN the user goes out of edit-profile mode without confirm, THEN show an alert message
- Acceptance Test:

    ```
    Feature: Manage user profile
    	As a user
    	I want to see my profile and edit it if I want to.
    	I want to see brief description of my goals with simple statistics

    Scenario:
    	When the user is on the profile page
    	THEN the user can see their photo, user name, contact, biography,
    	tags with statistics, and goal history.
    Scenario:
    	WHEN the user click edit-profile button
    	THEN the user will 
    Scenario:
    	WHEN the user click on a goal in the goal history
    	THEN the user will be redirected to a detailed goal page in the “goal-specific-dashboard” page.
    	
    Scenario:
    	Given the user is on the profile page
    	The user can see the edit button on the top right side of the page
    	WHEN the user clicks on the edit button
    	THEN the user will enter the edit mode
    ```