## Table of Contents
- [Sprint Goals](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#sprint-goals)
- [Sprint 2 Boards](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#sprint-2-milestone)
- [User and Tech Stories](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#usertech-stories)
- [Tests](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#tests)
- [Sprint Dates](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#sprint-dates)
- [Demo Date](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#demo-date)
- [Sprint Demo](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#sprint-demo)
- [Sprint Retrospective](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#sprint-retrospective)
- [Sprint 2 IARs](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#sprint-1-iars)
- [Scrum Meeting Notes](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#scrum-meeting-notes)
- [Notes](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-2#notes)


## Sprint goals
For this sprint, our team aims to complete 2 user stories. The user stories consist of small feature additions. One user story is about deleting the link on an existing task. The second user story is about allowing the user to set a task as a priority. 

- Estimated Velocity
  - 2 User Stories
  - 4 Developers 
  - The total amount of estimated time is 4 hours 30 mins
<br/>

- Actual Velocity
  - 2 User Stories
  - 4 Developers
  - The total amount of estimated time is 6 hours
      


## Sprint 2 Milestone
   - [Sprint 2 Board](nbabu/cis3760-section2-group6%"Sprint 2")
   - [Project Backlog](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/boards/326)

## User/tech stories

1) As a user, I want to be able to delete the link on an existing task so that I can remove any links I no longer need. [Commit Link](b8f44b539815991f3c1a0c4827a88c2f78541595)

   - Add a button beside the link section (Front-end): [Commit Link](420f7bc908ac75d86df6279eb3a409cba644b7ae)
   - When that button is clicked the link will be deleted (Back-end): [Commit Link](7a3642cd71e66241e8481042a44ba75f8497fa93)

   <br/>

    **Status:**
    Completed

    **Time Estimated:** 
    2 hours
    <br/>
    2 Developers * 1 hour = 2 hours

    **Actual Time:**
    3 hours<br/>
    Front-end: 1 Developer * 2 hours = 2 hours<br/>
    Back-end: 1 Developer * 1 hour = 1 hour
   

    **Issue Link:**
    [User Story](nbabu/cis3760-section2-group6#37)

    **Why was this change made/what problem is this trying to solve** <br/>
    This addition was made so that the user can quickly delete a link from a task with ease. 

    **Definition of Done** <br/>
    When this issue has been verified with JUnit testing for the back end, systems testing for the front end and merged into the master branch.

    **Acceptance Criteria** <br/>
    - There is a button beside the link section in the task form that allows the user to delete a link.
    - This change is saved to that task so that when the user opens that task the link is not there.
    <br/>

    **Demo** <br/>
    The user creates a new task with a link that gets added to the main page. The user then clicks on the task and opens up the task form. The user clicks on the delete link button and the link is deleted. The user closes the task form and opens it again to show that changes have been saved.

<hr/>

2) As a user, I want to set the priority of a task so that I can distinguish between which tasks are a priority and which tasks are not as important. 
    - Add a priority toggle to the task form (Front-end) [Commit Link](7dd028d59ef5a867ef4e980e282e5231fa6a3131)
    - When the button has been toggled then that task is set as a priority (Back-end) [Commit Link](7dd028d59ef5a867ef4e980e282e5231fa6a3131)
    - When the priority toggle has been set, then a red exclamation mark shows on that task on the main page (Front-end) [Commit Link](7dd028d59ef5a867ef4e980e282e5231fa6a3131)

    <br/>

    **Status:**
    Completed

    **Time Estimated:**
    2 hours 30 mins
    <br/>
    1 Developer * 1 hour = 1 hour <br/>
    1 Developer * 1 hour 30 mins = 1 hour 30 mins

    **Actual Time:**
    3 hours
    <br/>
    1 Developer * 2 hour = 2 hour <br/>
    1 Developer * 1 hour = 1 hour

    **Issue Link:**
    [User Story](nbabu/cis3760-section2-group6#56)

    **Why was this change made/what problem is this trying to solve** <br/>
    This addition was made because it will make it easier for the user to distinguish between which tasks are a priority and which tasks are not. Additionally, this is a good way to improve organization.

    **Definition of Done** <br/>
    When this issue has been verified with JUnit testing for the back end, systems testing for the front end and merged into the master branch.

    **Acceptance Criteria** <br/>
   - There is a toggle switch inside the task form for priority 
   - When the switch is toggled the task is set as a priority
   - When that task form is closed, the user will be able to see a red exclamation mark on the task overview that signifies that the task is a priority.

    <br/>

    **Demo** <br/>
    The user opens up a task and clicks on the toggle switch to set that task as a priority. The user closes the task form. Now the user should be able to see a red exclamation mark signifying that the task is a priority on the task overview.


## Tests
**User Story 1**<br/>
- Systems Test for change in add todo form layout - now includes a cancel link button. Clicked on the plus button and opened up the task form. The cancel button is beside the link. <br/>
  <img src="cancelLinkButtonNewTask.png" alt="newTaskcancelLinkButton" width="185" height="300"/>

- Systems Test for change in add todo form layout - now includes a cancel link button. Clicked on an existing task and the task opens up. The cancel button is beside the link. <br/>
  <img src="cancelLinkExistingTask.png" alt="existingTask" width="185" height="300"/>
  <img src="cancelLinkButtonExistingTask.png" alt="existingTaskCancelLinkButton" width="185" height="300"/>
- JUnit testing for link deletion: [Commit Link](2b95264659bdcc09d494e56cff4d4e4534dcf26b)

**User Story 2**<br/>
- JUnit testing for priority toggle: [Commit Link](bf54d2287aec6b3eb748de1644bfb000e41d8b64)
- System Test for adding a priority to a task - now includes a toggle that allows you to set that task as a priority. Clicked/created a task, toggled the priority toggle. The task card indicated that its a priority. Closed the task card, the task bar shows an exclaimation mark to indicate its a priority. 
 <img src="BlankWithToggle.PNG" alt="BlankWithToggle" width="185" height="300"/>
 <img src="FilledWithToggleOff.PNG" alt="FilledWithToggleOff" width="185" height="300"/>
 <img src="SubmittedNoPriority.PNG" alt="SubmittedNoPriority" width="185" height="300"/>
 <img src="FilledWithToggleOn.PNG" alt="FilledWithToggleOn" width="185" height="300"/>
 <img src="SubmittedPriority.PNG" alt="SubmittedPriority" width="185" height="300"/>


## Sprint Dates
February 25, 2021 to March 10, 2021

## Demo Date
March 10, 2021

## Sprint Demo
[Sprint Demo Slides]()

## Sprint Retrospective

**_Sprint Reflection_**

The sprint went very well. This was our shortest sprint yet because of the midterm on March third, so we had to organize ourselves around a shorter period of time (around 1 week). Also because of this specific circumstance, as a team, we chose to develop simpler user stories that could work in tandem with our previous modifications. This allowed for a quicker overall velocity in comparison to the last sprint. The shorter deadline played a role in this, but our team also has been working on this codebase for longer and we are all getting more familiar with how everything should work and merge together. Our team is working well towards being more efficient and getting things done faster.


**_How well did the team estimate sprint velocity?_**

In sprint 1, our velocity estimation was 1 hour less than our actual time; we estimated 9 hours and it took us 10 hours to complete all the tasks in the sprint. In this sprint (sprint 2), we estimated that it will take us a total of 4 hours and 30 minutes to complete all the user stories. However, it took us 6 hours to complete both the user stories. From these numbers, we can analyze that the team underestimates the time required to finish the user stories. In the future, the team should aim to get better at velocity estimation. We can infer that the reason for this underestimation is because the team estimates based on the assumption that the whole team is comfortable with android programming. In reality, some members are still learning android programming simultaneously while completing user stories during the sprints. In the future, we should increase our time estimate for the velocity to account for this extra learning time.


**_What are the good things we did?_**

The team works well with each other. Our sprints are usually structured such that the team would decide on which stories to focus on during the sprint and then break each story into multiple subtasks. The team members would then choose which user story they would prefer working on. The team will always have at least two developers working on one story. This technique has been really helpful as the two developers can collaborate and help each other out as needed. This lessens the burden and stress of the individual developer and also prescribes to agile development methodology. The team also managed their time well during this sprint. Despite the team members having a midterm to prepare for, the team was able to manage their time well enough to complete all the user stories before the last day of the sprint. Some sub-tasks were dependent on one another which needed to be prioritized and completed before the other sub-tasks. The team members coordinated among themselves to complete the priority sub-tasks first and have that done so that another team member can have enough time to complete the dependent task. Good prioritization, time management, and coordination via communication allowed us to ensure everyone was able to complete their tasks promptly, and stay on track. Additionally, the team communicated effectively to ensure any issues that arose were swiftly mitigated. For example, during this sprint, a team member committed to their branch without merging from the master branch to get all the changes from the last sprint. Then when they tried to merge with the master branch some issues and error messages would not allow for that to happen. This issue was communicated with the whole team and all the team members worked together to solve this issue by the sprint deadline. 


**_What could we have done better?_**

Something that our team could have done better during this sprint is estimating our velocity. This is the second sprint in a row that we have underestimated the velocity of our user stories. Our first user story, the link deletion button, took 1 hour longer than estimated. Our second user story, the priority toggle, took 30 minutes longer than estimated. Since this has now occurred two sprints in a row, it is evident that the team needs to estimate velocity more accurately. Team members should also discuss any possible challenges they may have with completing their user stories, such as lack of programming experience. When identified, any potential setbacks can be considered when estimating velocity for those user stories.  

Another thing that our team could have done better during this sprint is improving upon our GitLab skills. During this sprint, we had multiple merge conflicts. The first merge conflict occurred because both of our user stories included code changes within the same files. The second merge conflict occurred due to a problem within a team members branch, which required us to create an entirely new branch to fix it. Knowing how to properly push, pull and merge using GitLab is crucial to our project so that no work is lost or overwritten during merging. Also, the team did not use meaningful commit messages during this sprint, so using the method outlined in lectures would be beneficial for organizational purposes in future sprints. 


**_What are concrete ideas about how we could improve in the future?_**
	
Some concrete ideas about how we could improve in the future are by streamlining communication between members. This is because for connecting the two parts of the user story, it usually takes some time for us to merge and get the changes into master. This can be seen in the burndown chart where an issue was open for several days and this was due to technical issues such as merging, not because the issue wasn’t completed. Solving problems such as merge conflicts and communicating to get a finalized product is something that could be improved on for the future.

Another idea on how to improve in the future is by improving our knowledge and expertise on how to use Git. This was because we ran into issues with branches and the recency with branches between each other and master. This led to us spending time fixing the branches and spending time on getting them up to date so we could work on the stories. The levels of familiarity with Git vary between members, and having each member acquire a good understanding of Git would speed up productivity as each member would be able to solve any issues that arise by themselves and not need other members’ help. For future sprints, this could be a tech story to be completed by each member. 


## Sprint 1 IARs
- [Daniel's IAR]()
- [Gevin's IAR]()
- [Kaitlyn's IAR]()
- [Nareshri's IAR]()

## Scrum Meeting Notes
- **Meeting 1:**
  - Date: Feb 25, 2021
  - Participants: Gevin, Daniel, Kaitlyn, Nareshri
  - Team members came prepared for the next sprint by having read the project manual and the associated rubrics
  - Team members also performed backlog refinement by getting rid of unnecessary stories and adding new stories.
  - Team members discussed which stories to choose from the main project backlog
  - Team members then divided the user story into subtasks
  - Team members assigned tasks to themselves
  - Team discussed due dates for the sprint 2 coding (March 5), testing (March 7), and final demo (March 9)
  - Scrum master updated the project wiki and set up the sprint 2 milestone board

<br/>

- **Meeting 2:**
  - Date: Mar 1, 2021
  - Participants: Daniel, Kaitlyn, Nareshri, Gevin
  - Team members discussed what they completed from the last sprint meeting
    - 1 user story completed by 2 team members working on front-end and back-end
    - Front end part of another user story was completed by 1 team member. Ready for backend implementation.
  - During the meeting, the team worked on some documentation and testing
    - The completed story was merged with the master and issues were closed
    - Testing screenshots and Junit testing was committed and added to the sprint wiki
  - There was an issue with a team member's computer crashing. That team member had finished and committed their work to their branch. That branch was not merged yet with the new master branch changes. As a result, another group member will have to merge the master with the branch and then copy and paste the changes and push them into that team member's branch.
  - Team members discussed what are the next deliverables before the next meeting
    - Clean up branch issue
    - Start the backend 
    - Testing and documentation
  - Next Meeting on Thursday, March 4th, 2021 at 7 pm
  - Scrum master updated the project wiki

<br/>

- **Meeting 3:**
  - Date: Mar 4, 2021
  - Participants: Kaitlyn, Nareshri, Gevin, Daniel
  - team members discussed what they completed from the last sprint meeting
    - completed the second user story
    - Tested the Second User Story
    - Merged the Second Story into the main (there was a merge conflict)
    - Group member solved the merge conflict so everything is now up to date
  - During the meeting, the team discussed what is left to do
  - During the meeting, the team discussed the demo and discussed the division of parts.
  -  Team Members discussed what the next deliverables are before the next meeting
    - Send the sprint demo slides
    - Finish the documentation on GitLab wiki
    - Prepare some parts of the Demo (rest will be finished during the next meeting)
  - Next Meeting on Monday, March 8th, 2021 at 1 pm
  - Scrum master updated the project wiki with meeting details
  
<br/>

- **Meeting 4:**
  - Date: Mar 8, 2021
  - Participants: Nareshri, Gevin, Daniel, Kaitlyn
  - Team members discussed what they completed from the last sprint meeting
    - Some members completed the slides for the demo
    - Issue with a branch
  - During the meeting, the team discussed what is left to do
    - Rest of the slides need to be completed
    - Team needs to practice the demo
    - Finish the documentation on GitLab Wiki
  - In the meeting, the team successfully fixed the branch issue and now the branch is fully functioning!
  - Team Members discussed what the next deliverables are before the next meeting
    - Finish the slides
    - Documentation on GitLab Wiki
  - Next Meeting on March 9, 2021

<br/>

- **Meeting 5:**
  - Date: Mar 9, 2021
  - Participants: Gevin, Daniel, Kaitlyn, Nareshri
  - Team members discussed what they completed from the last spring meeting
    - Completed all the slides
    - Added some documentation on GitLab Wiki
  - During the meeting, the team discussed what is left to do
    - Practice the demo
    - Add the rest of the documentation on GitLab Wiki
  - In the meeting, the team practiced the demo a couple of times while timing the practices and finished the documentation on GitLab Wiki.
  - Next Meeting the team will finish practicing before the demo 
  - Next Meeting on March 10, 2021

## Notes:
- Second user story first subtask was manually merged (copied and pasted) into another branch due to a branch issue (would not allow the team member to push code), hence same commit link was documented.
