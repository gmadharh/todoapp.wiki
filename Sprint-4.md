## Table of Contents
- [Sprint Goals](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-goals)
- [Sprint 4 Boards](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-4-milestone)
- [Sprint Burndown/Burnup Charts and Analysis](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-burndownburnup-chart-and-analysis)
- [User and Tech Stories](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#usertech-stories)
- [Story Completion](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#story-completion)
- [Team Allocations and Commit & Merge Links](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#team-allocations-and-commit-merge-links-completed-stories-only)
- [Backlog Refinement](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#backlog-refinement)
- [Sprint Dates](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-dates)
- [Demo Date](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#demo-date)
- [Sprint Demo](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-demo)
- [Post-Mortem](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-post-mortem)
- [Sprint 4 IARs](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#sprint-4-iars)
- [Scrum Meeting Notes](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#scrum-meeting-notes)
- [Notes](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#notes)
- [Team Calendar](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#team-calendar-for-sprint-4)


## Sprint goals
For this sprint, our team aims to complete 3 user stories. The user stories consist of larger features related to categories. Our first user story is about allowing the user to add tasks to a category folder. The second user story is giving the user the ability to delete a category folder and all of its associated tasks in one swipe. The final user story is allowing the user to delete individual tasks from inside a category folder.

<hr/>

- **Estimated Velocity**
  - **3** User/Tech Stories
  - **4** Developers
  - The total amount of estimated time is **29 hours**
  - Average hours per team member: **7 hours 15 mins** = 29 hours / 4 Developers

<hr/>

- **Actual Velocity**
  - **3** User/Tech Stories
  - **4** Developers
  - The total amount of actual time is **28 hours**
  - Average hours per team member: **7 hours** = 28 hours / 4 Developers
      
<hr/>

- **Uncompleted User Stories**
  - None



## Sprint 4 Milestone
   - [Sprint 4 Board](nbabu/cis3760-section2-group6%"Sprint 4")
   - [Project Backlog](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/boards/326)


## Sprint Burndown/Burnup Chart and Analysis
<img src="sprint4BurndownChart.png" alt="sprint4BurndownChart" width="400" height="400"/>
<img src="sprint4BurnupChart.png" alt="sprint4BurnupChart" width="400" height="400"/>

- The Burndown Chart (Image 1) displays the team's progress throughout this sprint. The chart compares total open issues to the number of days. This helps the team refine the sprint velocity and estimate how many user stories they can implement per sprint.
- The Burnup Chart (Image 2) also displays the team's progress throughout this sprint. The chart compares total issues to the number of completed issues to the number of days. This chart shows where the team is in relation to their target. The target is the total number of issues. Similar to the burndown chart, it helps refine the team's estimates and projected velocity.
- Both of these charts help the team analyze how much work they have left in the sprint as well as how much time they have remaining in the current sprint.
- Both of these charts are a snapshot of the team's progress at any given point in time.
- The burndown chart for Sprint 4 shows that the team started with 9 total issues, these were the uncompleted issues transferred from the previous sprint. 
- The team was not sure if they could complete a major user story by the end of this sprint, so in order to figure that out, the team took some time to individually try to implement the code for that user story [See the notes section for more information](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-4#delay-in-initial-sprint-backlog-refinement-breaking-down-user-stories-into-subtasks). This process is illustrated in the little bump in the chart around March 29th. 
- Once the team was clear on which user stories they were going to implement in this sprint, they broke the user stories down into subtasks. This is illustrated in the large spike in the graph.
- The burndown chart then starts declining steadily. This shows that the team started working on and closing the subtasks. Mostly, the trend is consistently going down. This means that the team was working on and closing issues almost every day.
- The burndown chart declines all the way to 0. This means that the team completed all the user stories and associated tasks in this sprint.
- The burnup chart shows similar information. The blue total line shows when the team was deliberating about the large user story. It also shows an upwards spike which shows when the team added subtasks to their sprint backlog. 
- In the burnup chart, the orange line shows the completed issues. The trend shows a steady upwards trend, which shows the team was closing issues almost every day.
- In the sprint 4 burnup chart, the blue trend line and the orange trend line are connected. This means that the team has completed all of their user stories and subtasks that they had assigned to this sprint. 

## User/tech stories

1) **As a user, I want to be able to add tasks to a category folder so that I can stay organized.**
    - Sub-Task 1: Add dropdown box in task form that displays the existing categories (Front end) - 2 hours [Commit Link](e0041e5ddddf1db2fcafb83098af1832b1de71b7)
    -  Sub-Task 2: When the user selects a category from the dropdown and saves the task, the task will be put into the corresponding category folder (Back end) - 3 hours [Commit Link](00bc81b8fa0af4d226ba518575d6f61aefb63f1f)
    - Sub-Task 3: The task will be displayed inside the category folder when the category is selected (Front end) - 2 hours [Commit Link](09bd8c8d61da94b5fae94eee1debbc869aa5857e)
    - Sub-Task 4: When the user changes a task's category from its current category to "none", that task should be removed from that category's page and should be placed back on the main page - 2 hours [Commit Link](33c330b46f9d34563535eabe292beb05d6bb5c79)
    - Sub-Task 5: When the user changes a task's category from its current category to another category, that task should be removed from the old category's page and should be placed inside the new category's page - 2 hours [Commit Link](33c330b46f9d34563535eabe292beb05d6bb5c79)
    - Sub-Task 6: When a task is saved to a category, the spinner inside the task form should be set to that category - 2 hours [Commit Link](042ea497b8ad3b81243d077d953334e65e99e8c3)

    <br/>

    **Status:**
    Completed

    **Time Estimated:**
    13 hours (1 day 5 hours)

    **Actual Time:**
    12 hours (1 day 4 hours)
   

    **Issue Link:**
    [User Story 1](nbabu/cis3760-section2-group6#62)

    **Why was this change made/what problem is this trying to solve** <br/>
    This addition was made so that the user can add their tasks into different categories for better organization. It will also help the user easily find related tasks. Previously, this application had all the tasks on the main page without any sort of classification. For example, a work-related task would be above and another work-related task would be near the bottom of the list. This made it difficult for the user to group related tasks together and the application lacked proper organization. According to the assignment specifications, our application must include the organization of multiple items of the same type; this was another reason for the addition of this feature. Upon the implementation of this feature, the user will be able to assign a task to a pre-existing category. This task will not be displayed on the main page and will show up inside the category folder. Example: The school category may contain tasks such as study for math, study for English, and study for chemistry. Each of these tasks will be assigned to the school category via a drop-down. The user will click on the category and the tasks will show up. 

    **Definition of Done** <br/>
    When this issue has been tested via system testing for the front end and JUnit testing for the back end and merged into the master branch.

    **Acceptance Criteria** <br/>
    - There is a dropdown box in the task form 
    - That task form displays all the existing categories
    - Upon selecting a category from the dropdown, that task should now be displayed inside the corresponding category folder.
    - When the task form is opened up again, the same category should still be selected in the drop-down.
    - The task should be gone from the main page.
    - When the task's category is set to "none", the task should be gone from the category page and placed on the main page.
    - When the task's category is changed from one category to another, the task should be gone from the old category page and be placed in the new one.


    <br/>

    **Demo** <br/>
    The user will click on an existing task. Once the task form opens up, the user will click on the drop-down box and select a category. Once the form is closed, that task will be gone from the main page and be inside the category folder. When that task's category is changed again, it now shows up in the new category and is gone from the old category. Finally, that task's category is changed to "none". The task should be gone from the category page and should be displayed on the main page.


    **User Story 1 Tests** <br/>

      - **Sub-Task 1:** Systems testing for adding a spinner (drop-down menu). A drop-down menu is displayed inside the task form. When the user creates a category, this category (along with all other categories) is displayed in the spinner menu. A default none option is always available in the spinner for when the user does not want to assign a task to a category. <br/>

        - Test how the drop down looks when no option is selected yet and when a category option is selected:<br/>
          <img src="userStory3DropDown/userStory3TestLookOfDropdown.png" alt="userStory3TestLookOfDropdown" width="185" height="300"/>
          <img src="userStory3DropDown/userStory3TestlookOfDropdownChosen.png" alt="userStory3TestlookOfDropdownChosen" width="185" height="300"/>

        - Test how the drop-down spinner looks when there are no categories created:<br/>
          <img src="userStory3DropDown/userStory3TestNoCategories.png" alt="userStory3TestNoCategories" width="185" height="300"/>
          <img src="userStory3DropDown/userStory3TestNoCategoriesDropdown.png" alt="userStory3TestNoCategoriesDropdown" width="185" height="300"/>

        - Test how the drop-down spinner looks when there are multiple categories created:<br/>
          <img src="userStory3DropDown/userStory3TestCategories.png" alt="userStory3TestCategories" width="185" height="300"/>
          <img src="userStory3DropDown/userStory3TestCategoriesDropdown.png" alt="userStory3TestCategoriesDropdown" width="185" height="300"/>

    - **Sub-Task 2:** [JUnit Test Commit Link](229d48665ae1a16259d726945f39e5018ad28cd7)
    - **Sub-Task 3:** [JUnit Test Commit Link](0fc8d3ea15306d10af94edcac74d6f37a9106204)
    - **Sub-Task 4:** [JUnit Test Commit Link](0fc8d3ea15306d10af94edcac74d6f37a9106204)
    - **Sub-Task 5:** Systems testing for moving a task from a category to another category. There is a task in one category and is then changed to another one. After viewing the second category, the task has moved there and been removed from the previous category. Now it works as expected and according to the acceptance criteria.<br/>
      ![Sprint4UserStory62Task83](Story2Subtask5.gif)

    - **Sub-Task 6:** Systems testing for saving the spinner's set position. A drop-down menu (spinner) is displayed inside the task form. When the user sets it to a category, the task goes inside the category. When the task is opened again, the spinner is still set to what the user previously chose. Before this task, the drop-down would go back to displaying none as its chosen position in the spinner if the task form is opened again. Now it works as expected and according to the acceptance criteria.<br/>
      ![Sprint4UserStory62Task83](Sprint4UserStory62Task83.gif)

    <hr/>

2) **As a user, I want to be able to delete a category and the tasks inside it in one click so that I can save time when deleting multiple tasks in the same category.**
    - Sub-Task 1: Slide to delete the category folder (Front end) - 1 Hour [Commit Link](e4021bc3552dd0fa07ad7aa840da81c93c102ae9)    
    - Sub-Task 2: Snackbar (message) to ask for confirmation if the user wants to delete the category and all of its tasks (Front end) - 1 hour  [Commit Link](0b97f5ad55958a340107f21ce2b24b03d4e64760)
    - Sub-Task 3: Confirmed Delete: Delete all tasks in category (Back end) - 4 hours [Commit Link](e4021bc3552dd0fa07ad7aa840da81c93c102ae9)
    - Sub-Task 4: Confirmed Delete: Delete category (Back end) - 1 hour [Commit Link](e4021bc3552dd0fa07ad7aa840da81c93c102ae9)
    - Sub-Task 5: Deny Delete: The folder bar should be back on the screen - 2 hours [Commit Link](206efb99aff48cfecb38159e1824dfc406a5d91a)
    - Sub-Task 6: Deny Delete: The tasks should still be inside that folder - 2 hour [Commit Link](206efb99aff48cfecb38159e1824dfc406a5d91a)

    <br/>

    **Status:**
    Completed

    **Time Estimated:**
    11 hours

    **Actual Time:**
    11 hours
   

    **Issue Link:**
    [User Story 2](nbabu/cis3760-section2-group6#20)

    **Why was this change made/what problem is this trying to solve** <br/>
    This addition was made so that the user can delete a category they no longer need. Additionally, this will make it easier to remove a group of related tasks. Previously, the application did not contain categories, only tasks. The tasks could be deleted by sliding/swiping horizontally. The team has added the add new category feature as well as adding tasks to that category feature. However, there is no way to delete these category folders. This is why this user story was created. Upon implementing this feature, users will be able to delete the category folder by swiping horizontally (to stay consistent). But what will happen to the tasks once the category is deleted? In order to address this problem, the team decided that upon deletion of the category, the related tasks inside would also get deleted. This will make it easier for the user to delete multiple tasks at once.

    **Definition of Done** <br/>
    When this issue has been tested via system testing for the front end and JUnit testing for the back end and merged into the master branch.

    **Acceptance Criteria** <br/>
    - The category slides horizontally
    - A message shows up when the user slides a category horizontally asking for confirmation if they actually want to delete or not.
    - The confirmation message contains an undo button.
    - If they confirm the deletion by not pressing the undo button, then the category and all of its corresponding tasks will be removed from the main page.
    - **Everything** is deleted so that nothing shows up in the front end and the backend.
    - If they undo the deletion, then the category and all of its corresponding tasks will come back on the main page.


    <br/>

    **Demo** <br/>
    The user will slide an existing category horizontally to delete that category. A message should show up asking the user if they want to delete or not. If the user wants to delete, the user will not press the undo button; the category and all of the corresponding tasks should be gone from the main page. The user goes through the process again with another category, but this time they deny the deletion by pressing the undo button. In this case, all of the categories and the corresponding tasks should come back on the main page.

    **User Story 2 Tests** <br/>

      - **Sub-Task 1:** Systems testing for sliding a category to delete. The category now slides horizontally as a normal to-do item would. <br/>
        ![Sprint4Userstory20Task74](Sprint4Userstory20Task74.gif)
      - **Sub-Task 2:** Systems testing for asking the user for confirmation of the deletion. When a category is slid, a snack bar popup shows up at the bottom asking the user if they want to delete this particular category as well as all of its associated tasks. This snack bar pop-up has an undo button, which would give the users the option to undo the deletion.<br/>
        ![Sprint4Userstory20Task75](Sprint4Userstory20Task75.gif)
      - **Sub-Task 3:** Confirm deletes all the tasks within a category folder when their parent category is slid across the screen
        ![Sprint4Userstory2Task3](Story2Subtask2n3.gif)
      - **Sub-Task 4:** Confirm deletes the category folder when the category is slide across the screen
        ![Sprint4Userstory2Task4](Story2Subtask2n3.gif)
      - **Sub-Task 5:** if a category is slid across the screen an 'undo' snack bar pop appears, if the user clicks to undo it reverts the deletion, and the tasks within the category re-appear
        ![Sprint4Userstory2Task5](Story2Subtask5n6.gif)
      - **Sub-Task 6:**if a category is slid across the screen an 'undo' snack bar pop appears, if the user clicks to undo it reverts the deletion, and the category re-appears
        ![Sprint4Userstory2Task5](Story2Subtask5n6.gif)


<hr/>

3) **As a user, I want to slide to delete individual tasks inside a category folder.**
    - Sub-Task 1: Allow the user to slide a task to the left inside a category page - 1 hour. [Commit Link](7cc8384937a087265c45865e5cd09ccae86c2915)
    - Sub-Task 2: When a task is slid to the left from inside a category page, remove it from that category's page (Front End) - 1 hour. [Commit Link](7cc8384937a087265c45865e5cd09ccae86c2915)
    - Sub-Task 3: When a task is slid to the left, delete the task (Back End) - 2 hours. [Commit Link](6a532efe14acf6238077d7f7b62e80b60a2b24d1)
    - Sub-Task 4: Display a snack bar (message) with a button that allows the user to undo the deletion - 1 hour. [Commit Link](14beaa8074584c4c3b21ff81c8571df69c237b89)

    <br/>

    **Status:**
    Completed

    **Time Estimated:**
    5 hours

    **Actual Time:**
    5 hours
   

    **Issue Link:**
    [User Story 3](nbabu/cis3760-section2-group6#84)

    **Why was this change made/what problem is this trying to solve** <br/>
    This addition was made so that the user can delete a task inside a category without having to delete the whole category and subsequent tasks. Previously, the application did not have this functionality implemented. Tasks within a category could not be deleted. The only way to delete these tasks was to delete the whole category. This is why this user story was created. Upon implementing this feature, the users will be able to delete the individual tasks from a category. 

    **Definition of Done** <br/>
    When this issue has been tested via system testing for the front end and JUnit testing for the back end and merged into the master branch.

    **Acceptance Criteria** <br/>
    - The tasks inside a category can slide
    - When the tasks are slid, a message appears with an undo button
    - When the tasks are slid, that task is deleted from the category (and subsequently the task is deleted from the app)
    - If the undo button is pressed, the task should be restored inside the category.


    <br/>

    **Demo** <br/>
    The user will slide an existing task within a category horizontally to delete that task. A pop-up will show up asking the user if they want to undo the deletion or not. The user does not click the undo button, hence the task gets deleted from the category and the app. The user goes through the process again with another task. They slide the task horizontally to delete a task, a message shows up with an undo button. The user presses the undo button. The task is restored inside the category. 

    **User Story 3 Tests** <br/>

      - **Sub-Task 1, 2, 4 (Front end):** Slide to the left, snackbar is displayed, press undo button. When undo is pressed, the task is restored on the screen.<br>
<img src="Sprint4_UserStory3.gif" alt="Sprint4_UserStory3" height="300" /> <br>
      - **Sub-Task 3 (Back end):** [Commit Link](6d71ec637cbed7dfaeee43d88576e90a6f3023f7)


## Story Completion
| User Story   | Subtask | Status        |
|--------------|---------|---------------|
| User Story 1 | 1       | Completed     |
|              | 2       | Completed     |
|              | 3       | Completed     |
|              | 4       | Completed     |
|              | 5       | Completed     |
|              | 6       | Completed     |
| User Story 2 | 1       | Completed     |
|              | 2       | Completed     |
|              | 3       | Completed     |
|              | 4       | Completed     |
|              | 5       | Completed     |
|              | 6       | Completed     |
| User Story 3 | 1       | Completed     |
|              | 2       | Completed     |
|              | 3       | Completed     |
|              | 4       | Completed     |

## Team Allocations and Commit & Merge Links (Completed Stories Only)
| User Story   | Merge Link                                     | Subtask | Commit Link                                             | Team Member |
|--------------|------------------------------------------------|---------|---------------------------------------------------------|-------------|
| User Story 1 | [Merge Link](nbabu/cis3760-section2-group6!17) | 1       | [Commit Link](e0041e5ddddf1db2fcafb83098af1832b1de71b7) | Nareshri    |
|              |                                                | 2       | [Commit Link](00bc81b8fa0af4d226ba518575d6f61aefb63f1f) | Gevin       |
|              |                                                | 3       | [Commit Link](09bd8c8d61da94b5fae94eee1debbc869aa5857e) | Gevin       |
|              |                                                | 4       | [Commit Link](33c330b46f9d34563535eabe292beb05d6bb5c79) | Gevin       |
|              |                                                | 5       | [Commit Link](33c330b46f9d34563535eabe292beb05d6bb5c79) | Gevin       |
|              |                                                | 6       | [Commit Link](042ea497b8ad3b81243d077d953334e65e99e8c3) | Nareshri    |
| User Story 2 |  [Merge Link](nbabu/cis3760-section2-group6!18)                                              | 1       | [Commit Link](e4021bc3552dd0fa07ad7aa840da81c93c102ae9)                                                        | Nareshri    |
|              |                                                | 2       | [Commit Link](0b97f5ad55958a340107f21ce2b24b03d4e64760) | Nareshri    |
|              |                                                | 3       | [Commit Link](e4021bc3552dd0fa07ad7aa840da81c93c102ae9)                                                        | Daniel      |
|              |                                                | 4       | [Commit Link](e4021bc3552dd0fa07ad7aa840da81c93c102ae9)                                                       | Daniel      |
|              |                                                | 5       | [Commit Link](206efb99aff48cfecb38159e1824dfc406a5d91a) | Daniel      |
|              |                                                | 6       | [Commit Link](206efb99aff48cfecb38159e1824dfc406a5d91a) | Daniel      |
| User Story 3 |  [Merge Link](nbabu/cis3760-section2-group6!17)                                              | 1       | [Commit Link](7cc8384937a087265c45865e5cd09ccae86c2915) | Kaitlyn     |
|              |                                                | 2       | [Commit Link](7cc8384937a087265c45865e5cd09ccae86c2915) | Kaitlyn     |
|              |                                                | 3       | [Commit Link](6a532efe14acf6238077d7f7b62e80b60a2b24d1)                                                        | Kaitlyn     |
|              |                                                | 4       | [Commit Link](14beaa8074584c4c3b21ff81c8571df69c237b89) | Kaitlyn     |

## Backlog Refinement

**Deleted User Stories**
- None

**Added User Stories**
- As a user, I want to slide to delete individual tasks inside a category folder.
  - **Reason:** The team assumed that this would automatically happen when we implemented adding tasks inside the categories, however, this was not the case. Therefore, we added a new user story that will allow the users to delete individual tasks inside a category. 

## Sprint Dates
March 25, 2021 - April 07, 2021

## Demo Date
April 07, 2021

## Sprint Demo
[Sprint Demo Slides](Section2Team6Sprint4.pdf)

## Sprint Post Mortem

**What did the team do well?**

There are many things that the team did well throughout this project. Firstly, the team worked extremely well with each other. All the team members felt comfortable communicating their ideas and suggestions. 

Additionally, the team members managed their time really well and almost always managed to complete everything the team had planned for the sprint. The team’s division of the user story tasks was also done well. The tasks were fairly divided between the team members in terms of the team member’s skills. Almost every user story had at least 2 team members working on it. This was very helpful in case a team member needed help. There is another team member who has worked on that section of the code to help them out. The team also communicated effectively to ensure any issues that arose were mitigated. 

Finally, the team significantly improved when trying to estimate the velocity and time estimates of user stories over the course of this project (this is discussed in more detail in the sprint velocity section). 

**What issues arose during the project?**

Throughout the project, the team did have issues arise. These issues presented challenges which the team had to learn how to mitigate. The first issue involves GitLab. During Sprint 2, a team member had difficulty managing their branch, which was due to a lack of experience with GitLab. This required the team to create an entirely new branch for that team member, which posed the risk of potentially losing information and work that has been done. In addition, there were merge conflicts when merging almost every branch with the master during that sprint. Since these issues pose a risk to the work we have done, we decided to mitigate it with a tech story. This tech story was to learn how to properly and safely use GitLab and its tools. After the team completed this tech story, there was an immediate improvement during Sprint 3, which continued into Sprint 4, so this is no longer an issue. 

Another issue that arose during the project involves estimating velocity. From Sprint 1 to Sprint 3, the team did not accurately estimate velocity. To mitigate this, the team worked together to estimate velocity for Sprint 4. Instead of making a rough estimate, we looked through the code so we could consider any potential challenges that may arise during the process. This careful consideration allowed the team to improve for Sprint 4, so this is no longer an issue.
 
Also, an issue that the team faced in sprint 4 was when the team was not sure if they would be able to complete a large high priority user story. The high-priority user story was about adding tasks to a category. This was one of our Sprint 0 goals for the expansion of this application. Additionally, any category-related user stories were dependent on this user story being completed. For example, deleting tasks from inside a category wouldn't be possible if the user was not allowed to add tasks to a category. The team had 2 options to mitigate this. First, they could try to finish the large user story. However, if they failed in implementing this, they would have nothing to show for the demo at the end of the sprint. The second option was to take different user stories unrelated to categories. However, this would mean the team would not be able to complete a major goal from sprint 0. The team decided to take some time where each member individually will attempt the large user story and have a meeting to deliberate if implementing this user story was going to be possible or not for this sprint. In the meeting, one of the team members had gotten very close to implementing the large user story. Therefore, the team decided that they would implement that user story as well as the other user stories that were dependent on it. The team was successfully able to complete the large user story as well as all the dependent ones. This was through proper communication and distribution of ideas.

Lastly, for some user stories, our team had some issues completing their tasks due to the complexity of the source code. Throughout the project, we had to refine our backlog consistently. Some user stories were realized to be unrealistic to complete in the allocated time due to the complexity. Other user stories needed to be further expanded and broken down into more tasks due to the complexity. Refining the backlog helped mitigate this issue, as it allowed the team to work on smaller, more important tasks. Also, when larger user stories were broken down, it allowed more people to work on the same user story, which also helped to solve this issue.   

**How well the team estimated its Sprint velocity for each Sprint? Did this improve over time?**

The team has certainly improved in its estimation of sprint velocity over time. First, in sprint 1 our sprint velocity was underestimated; we needed more time than we estimated. Our estimation was 3 user/tech stories and a total estimated time of 9 hours. Our actual velocity was 3 user/tech stories and it took us 10 hours to complete. Using this information in the second sprint the team had a bit more discussion about our estimated velocity in order to try to improve our estimation. 

In the second sprint, the team’s estimated velocity was 2 user stories and a total estimated time of 4 hours 30 minutes. However, the team had underestimated the velocity again; the actual velocity was 2 user stories but it took the team 6 hours to complete. During the sprint retrospective, the team considered potential reasons for the underestimation. Since some of the team members were new to android programming, some team members required additional time to look up android concepts and syntax. Additionally, all the members were still getting used to the code base and its organization. 

Using this information, in sprint 3, we added a buffer of 1 hour to each estimate. As a result, in sprint 3, our estimated velocity was 30 hours and 30 minutes for 5 user/tech stories. Our actual time was 23 hours. Although this seems as if we have overestimated our velocity for this sprint, the team actually still underestimated the velocity. In sprint 3, the team managed to complete 3 user/tech stories instead of the goal of 5 user/tech stories. According to our estimate breakdown, the estimated time for those 3 users/tech stories was 17 hours 30 minutes. Essentially, in sprint 3, we have underestimated our velocity by approximately 5 hours. 

For sprint 4, the team had a lot of data from previous story estimations. We discussed during our sprint planning meeting how we can improve our estimation using all this data. The team first discussed how big each user story was. Previously we had just added 1 hour to each user story, but we now understand that each user story can be of different size and difficulty, hence that technique would not work. Next, the team talked about which team member would be doing which user story. This was important as different team members have different android programming skills and experience. Finally, we asked each team member how long it would take for them to do each task while considering the code they were working with. From there we created our user story estimations. In this sprint (sprint 4), we estimated a velocity of 3 user stories and a total estimated time of 29 hours. Our actual sprint velocity was 3 user stories and a total time of 28 hours. This shows that this time around we overestimated our total velocity by only 1 hour. This is a vast improvement from the previous sprints and the team can now confidently estimate their sprint velocity. 

**How well did the team coordinate project tasks across the team?**

The team coordinated project tasks very well across the team. When the team had sprint planning meetings, we would choose an ample amount of stories. We would split up these tasks into subtasks and assign them to each member of the team. We would assign these tasks based on each team members’ strengths and how familiar each person was with that part of the application. This worked very well as each person was working with what they were comfortable with and were able to contribute to the tasks at hand. Also, many of the stories had multiple people working on it at once. This meant that members had to communicate with each other to get certain tasks done. Our team had no problem doing this and were able to coordinate tasks between each other very efficiently. 

Also, a tool that provided a major source of organization and coordination for the team is GitLab. The GitLab boards section was a very resourceful tool for team members, as it could be referenced whenever a team member needed to be reminded of their assigned tasks. The GitLab Wiki was also very useful. Whenever a team member had a question related to the project or tasks, the Wiki was the first thing they would consult. The Wiki had all of the information that could be needed throughout the project, such as sprint goals, links to the board and backlog, a detailed view of each user/tech story, testing, progress charts, team allocation charts, backlog refinement, meeting notes, and project notes. Having all of this information accessible for consultation was extremely useful and effective for every team member. 

**How effective were the team communication tools that were used?**

Throughout the project, the team used Discord to communicate and coordinate our work. When a team member had a question that could not be answered via the Wiki, they could easily ask team members through our Discord channel. At the beginning of the project, the team agreed to use Discord as our main source of communication. We created a channel with locations for messaging each other via text and talking via voice chat. This allowed us to speak to each other using voice chat for our scrum meetings, as well as a message using text between meetings. Discord also allows users to “pin” messages. Throughout the project, any important messages or links, such as a link to our presentation, would be “pinned” to the channel. This allowed team members to be able to easily locate links or other important information. To conclude, both GitLab and Discord were extremely effective tools for communication throughout the project.

**What could be done differently to improve project planning and management in a future project?**

To improve project planning in the future there are a few minor things that our group could have done to improve project management and planning. First, when selecting an open-source code base we, as a team, should collectively run the code on our machines to see if it is simple to work with before starting on user stories. Understanding the language and tools that are being used is essential before any actual development begins. After the first sprint, we had most of the knowledge we needed, but it would have been easier if we had all these tools at our disposal initially.

Another suggestion would be to do a possible revamp of the code to meet our overall goals, instead of continuing using the original creator’s structure. For example, when we were adding features to the main index of the page, it built upon functionality that the original developer had made which did not intend for such updates (it would refresh the page at inconvenient times and change required .JSON files.) If we had revamped the code and made the structure more malleable to our plights, it would’ve enabled a smoother development process for future projects. 

Our scope for this specific project was slightly hindered because we were working on the same application as another group. As a result, we had to coordinate our functionality with theirs to ensure there was no overlap. This lack of freedom to create any features we desired made the process more difficult. In the future, if we did this project again, it would be better to ensure there is no overlap between our group and another.

Lastly, a way we could improve project management would be if we had an additional team member. Working in a team of four people, we were able to complete our tasks. However, if we had an additional team member, our velocity would be greatly improved. A team of five can usually get more things done than a team of four. This is mostly due to the fact that groups can split up tasks better and there is more room for learning from one another.


## Sprint 4 IARs
- [Daniel's IAR]()
- [Gevin's IAR](CIS3760_Sprint4.pdf)
- [Kaitlyn's IAR](CIS3760_IAR_Sprint4_KaitlynSteeves.pdf)
- [Nareshri's IAR](CIS3760_IAR_Nareshri_Sprint4.pdf)

## Scrum Meeting Notes
- **Meeting 1:**
  - Date: Mar 30, 2021
  - Participants: Gevin, Daniel, Kaitlyn, Nareshri
  - Team members came prepared for the next sprint by having read the project manual and the associated rubrics.
  - Team discussed information from the project manual about sprint 4
  - Team members also performed backlog refinement by getting rid of unnecessary stories and adding new stories.
  - Team tried to decide which stories to work on for this sprint.
    - Team was not sure if they could complete the main user story as it was particularly difficult and the team's knowledge was limited.
    - The other user stories were dependent on this main user story, so if the team did not manage to complete this, the other user stories would also remain incomplete.
    - The team decided to take half a day and each member should work on this user story independently and try to get it to work. If we feel that this story can be accomplished then we will use this story and all the dependent stories. Otherwise, we will have to choose different stories for the sprint backlog.
  - Before the next meeting, the team should work on the main category user story.
  - Scrum master updated the project wiki and set up the sprint 4 milestone board
  - Next Meeting on Wednesday, March 31, 2021 at 2:30pm

<br/>

- **Meeting 2:**
  - Date: Mar 31, 2021
  - Participants: Daniel, Kaitlyn, Nareshri, Gevin
  - Team discussed what they accomplished from the last scrum meeting
    - All the team members came with some code for the main user story 1
    - The team demoed to each other what they worked on for that user story
  - The team decided that this story was possible to complete in the given time.
  - Team members then divided the user story into subtasks
  - Team members assigned tasks to themselves
  - Team discussed due dates for the sprint 4 coding **(See calendar below)**
    - April 4, 2021: Finish all the user stories
    - April 5, 2021: Finish all the testing for all the user stories
    - April 5, 2021: Create the demo presentation slides
    - April 6, 2021: Practice Demo
    - April 6, 2021: Add any final changes to the sprint wiki
    - April 7, 2021: Final Project Demo
  - The team discussed all the tasks to be completed before the next scrum meeting:
    - Start working on the 3 user stories and regularly commit with meaningful commit messages
    - Add all the documentation for the user stories on the GitLab wiki 
    - Move the issue to closed once completed
  - Scrum master updated the project wiki and updated the sprint 4 milestone board
  - Next Meeting on Friday, April 2, 2021 at 6:00pm

<br/>

- **Meeting 3:**
  - Date: Apr 2, 2021
  - Participants: Kaitlyn, Nareshri, Gevin, Daniel
  - Team discussed what they accomplished from the last scrum meeting
     - team members are working on their tasks and making some progress but not completely finished
     - 1 more team members completed their user story
  - Team members discussed what issues they faced while doing their tasks
    - Had some issues completing the first user story due to a copy of the list of tasks items. However, this issue was resolved.
  - The team discussed all the tasks to be completed before the next scrum meeting:
    - Make more progress towards tasks and start the next user story if possible
    - Add all the tests on the GitLab Wiki
    - Add all the other documentation on the GitLab wiki 
    - Move the issue to closed once completed
  - Scrum master updated the project wiki and updated the sprint 4 milestone board
  - Next Meeting on Monday, April 5, 2021 at 6:00pm

<br/>

- **Meeting 4:**
  - Date: Apr 5, 2021
  - Participants: Nareshri, Gevin, Daniel, Kaitlyn
  - Team discussed what they accomplished from the last scrum meeting
     - Members started completing the testing
     - Scrum master created a checklist of things to do
  - Team members discussed what issues they faced while doing their tasks
    - None
  - The team discussed all the tasks to be completed before the next scrum meeting:
    - Add all the information to the demo slides
    - Complete all the testing
    - Double-check things on GitLab wiki and sprint board
  - Scrum master updated the project wiki with meeting notes
  - Next Meeting on Tuesday, April 6, 2021 at 10:00pm

<br/>

- **Meeting 5:**
  - Date: Apr 6, 2021
  - Participants: Gevin, Daniel, Kaitlyn, Nareshri
  - Team discussed what they accomplished from the last scrum meeting
     - Added more testing on the sprint wiki
     - Added all the information on the demo slides
  - The team practiced the demo
  - Before the next meeting the team will make more changes to the slides based on the feedback
  - Scrum master updated the project wiki with meeting notes
  - Next Meeting on Monday, April 7, 2021 at 10:00pm

<br/>

- **Meeting 6:**
  - Date: Apr 7, 2021
  - Participants: Daniel, Kaitlyn, Nareshri, Gevin
  - Team practiced the demo multiple times and gave each other feedback on how to improve.
  - Scrum master updated the project wiki with meeting notes


## Notes:
#### Delay in initial sprint backlog refinement - breaking down user stories into subtasks
  - The team had some user stories and tasks carried over from the previous sprint, however, they were not sure if they would be able to complete a large but major user story [#62](nbabu/cis3760-section2-group6#62) in this sprint. 
  - User story [#62](nbabu/cis3760-section2-group6#62) was about adding tasks to a category. This was one of our Sprint 0 goals for the expansion of this application. Additionally, any category-related user stories were dependent on this user story being completed. For example, deleting tasks from inside a category [(#84)](nbabu/cis3760-section2-group6#84) wouldn't be possible if the user was not allowed to add tasks to a category. 
  - Now the team had 2 options. First, they could try to finish [(#62)](nbabu/cis3760-section2-group6#62). However, if they failed in implementing this then they would have nothing to show for the demo at the end of the sprint. The second option was to take different user stories unrelated to categories. However, this would mean the team would not be able to complete a major goal from sprint 0. 
  - The team decided to take some time where each member individually will attempt [(#62)](nbabu/cis3760-section2-group6#62) and regroup to deliberate if implementing this user story was going to be possible or not for this sprint. 
  - Upon regrouping, one of the team members had gotten very close to implementing [(#62)](nbabu/cis3760-section2-group6#62). Therefore, the team decided that they would implement that user story as well as the other user stories that were dependent on it. So after this decision, the team broke down tasks into subtasks and began working on and closing issues.

#### Problems/Issues in the original code

- During Sprint 4, many members of the team ran into a common problem with updating the Task list when working with different activities and windows. This happened when we were working on implementing the Categories. This caused all of us with this problem to get stuck on our user stories until one of us solved this problem which would allow everyone's part to work. Ultimately, Gevin solved the problem by implementing a way to keep the Task list updated at all times, even when switching between different windows.

#### Team Calendar for Sprint 4
<img src="sprint4TeamDeadlines.png" alt="sprint4TeamDeadlines" width="800" height="600"/>