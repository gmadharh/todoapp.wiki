## Table of Contents
- [Sprint Goals](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#sprint-goals)
- [Sprint 1 Boards](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#sprint-1-milestone)
- [User and Tech Stories](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#usertech-stories)
- [Tests](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#tests)
- [Sprint Dates](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#sprint-dates)
- [Demo Date](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#demo-date)
- [Sprint Demo](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#sprint-demo)
- [Sprint Retrospective](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#sprint-retrospective)
- [Sprint 1 IARs](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#sprint-1-iars)
- [Issues with Code](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#issues-with-code)
- [Scrum Meeting Notes](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/wikis/Sprint-1#scrum-meeting-notes)


## Sprint goals

For this sprint, our team aims to complete 1 tech story and 2 user stories. The tech story consists of each member researching android development so that they can equally contribute to the development of the application. The user stories consist of small feature additions. One user story is about changing the default theme to a different color so that the user can have a more interesting theme. The second user story is about allowing the user to add a related link to each of the tasks.

- Estimated Velocity
  - 3 User/Tech Stories
  - 4 Developers
  - The total amount of estimated time is 9 hours

- Actual Velocity
  - 3 User/Tech Stories completed
  - 4 Developers
  - Total amount of actual time is 10 hours

## Sprint 1 Milestone
- [Sprint 1 Board](nbabu/cis3760-section2-group6%"Sprint 1")
- [Project Backlog](https://gitlab.socs.uoguelph.ca/nbabu/cis3760-section2-group6/-/boards/326)

## User/tech stories

1) Watch videos on android development so that all the team members can equally contribute to the development of the application. **Completed**

    **Time Estimated:**
    4 hours
    <br/>
    4 Developers * 1 hour = 4 hours

    **Actual Time:**
    4 hours
    <br/>
    4 Developers * 1 hour = 4 hours

    **Issue Link:**
    [Tech Story](nbabu/cis3760-section2-group6#41)

    **Why was this change made/what problem is this trying to solve** <br/>
    This tech story is needed so that the team can equally contribute to the development of the application

    **Definition of Done** <br/>
    The user has a basic idea of how to use android studio and how android development in java works.

    **Acceptance Critera** <br/>
    Each member has spent 2 hours watching youtube videos on android development and/or informational websites.

    **Demo** <br/>
    The videos/informational websites we watched/read helped us better understand how the application works. So to demo this tech story, we will demonstrate the original application and all of the features it contains.


2) As a user I want to open the application and see a default color theme so that my application looks a bit more interesting. **Completed**
    - Change the default color of the buttons: [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)
    - Change the default color of the text: [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)
    - Change the default color of the background of all the screens [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)
    - Change the default color of the task form: [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)
    - Change the default color for the calendar view: [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)
    - Change the default color for the clock view: [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)
    - Change the default color for dark mode screen [Commit Link](c50fa2e97c75687f727eba3d441b1697419c64b1)

    <br/>

    **Time Estimated:**
    2 hours
    <br/>
    2 Developers * 1 hour = 2 hours

    **Actual Time:**
    4 hours
    <br/>
    2 developers * 2 hours = 4 hours

    **Issue Link:**
    [User Story](nbabu/cis3760-section2-group6#44)

    **Why was this change made/what problem is it trying to solve:** <br/>
    This user story was added to improve the user experience. Changing the default color to a more interesting hue will make the app look more appealing.

    **Definition of Done** <br/>
    When this issue has been tested via system testing (to see if a different color theme on the app has been applied on every screen) and merged into the master branch.

   **Acceptance Criteria** <br/>
   - The color of the main page (without tasks) has changed from blue to dark pink (#B34180)
   - The color of the main page (with tasks) header has changed from dark blue and blue to dark pink (#B34180) and darkest pink (#822659).
   - The color of the task form header has changed from dark blue and blue to dark pink (#B34180) and darkest pink (#822659).
   - The color of the task form background has changed from light grey to dark grey (#212121)
   - The accent color for the buttons, lines, and secondary text has changed from light blue to light pink (#F8A1D1)
   - The color for the calendar view has changed from dark blue to light pink (#F8A1D1)
   - The color for the clock view has changed from dark blue to light pink (#F8A1D1)
   - The background of all the screens turns into a dark grey color (#212121) when the "switch to dark mode" checkbox is selected.
   - When the dark mode is selected, the accent color has changed from yellow to light pink (#F8A1D1)
   - When the dark mode is selected, the color of the main page (with tasks) header has changed from dark blue and blue to dark pink (#B34180) and darkest pink (#822659).
   - When the dark mode is selected, the color of the tasks on the main page changes from white to a dark grey color (#212121)
   - When the dark mode is selected, the color for the calendar view has changed from yellow to light pink (#F8A1D1)
   - When the dark mode is selected, the color for the clock view has changed from yellow to light pink (#F8A1D1)
   - When the dark mode is selected, the color of the task form header has changed from dark blue and blue to dark pink (#B34180) and darkest pink (#822659).
   - When the dark mode is selected, the color of the task form background has changed from light grey to dark grey (#212121)

    <br/>   

    **Demo** <br/>
    The user will open up the application to show the new color theme. The team will show the older application color theme to show the change manually (not through user interaction).


<br/>

3) As a user, I want to create a new task featuring a link so that I will be able to conveniently access task-related links. **Completed**
    - Add input field for the link (when creating the task): [Commit Link](c80d83c05d63bdd3f1521e7850af3bc02d600da5)
    - Add display section for the link (when viewing the saved task): [Commit Link](c80d83c05d63bdd3f1521e7850af3bc02d600da5)
    - Store link with other task information: [Commit Link](b31e4004a0eacf2a81d53990cdf0847eda9cd6fc)
    - Make a link in task display state clickable: [Commit Link](b31e4004a0eacf2a81d53990cdf0847eda9cd6fc)

    <br/>

    **Time Estimated:**
    3 hours
    <br/>
    2 Developers * 1.5 hours = 3 hours

    **Actual Time:**
    2 hours
    <br/>
    2 Developers * 1 hour = 2 hours

    **Issue Link:**
    [User Story](nbabu/cis3760-section2-group6#34)

    **Why was this change made/what problem is it trying to solve:** <br/>
    This user story was added to improve the application usability. By providing a separate field for links, the additional task information will be more organized. 	

    **Definition of Done** <br/>
    When this issue has been verified with JUnit testing for the back end, systems testing for the front end and merged into the master branch.
 
   **Acceptance Criteria** <br/>
   - There is a field in the task form that allows the user to enter a link.
   - The link is saved to that task so that when the user opens that task the link is there.
   - The link is clickable

    <br/>

    **Demo** <br/>
    The user will create a new task with a link. JUnit tests will be used to ensure it is properly saved with other task information. The user will then view the saved task, to ensure it is displayed as it was entered and saved. The user will also make sure the link is clickable.

## Tests
- JUnit Testing for storing link with other task information: [Commit Link](41423c8c5692df7c233466ae21ac81ae05d463d0)
- Systems Test for change in task layout - now includes a link field. <br/>
    <img src="toDoItem.png" alt="noLink" width="185" height="300"/>
    <img src="toDoItemFilled.png" alt="link" width="185" height="300"/>
- Systems Test for change in the default color theme - light mode (to see original theme see images in the readme of the repo) <br/>
    <img src="mainPageNoTask.png" alt="noTask" width="185" height="300"/>
    <img src="mainPageTasks.png" alt="Task" width="185" height="300"/>
    <img src="cal.png" alt="cal" width="185" height="300"/>
    <img src="clock.png" alt="clock" width="185" height="300"/>
    <img src="settingsTab.png" alt="settingsTab" width="185" height="300"/>
    <img src="settings.png" alt="settings" width="185" height="300"/>
    <img src="about.png" alt="about" width="185" height="300"/>
- Systems Test for change in the default color theme - dark mode (to see original theme see images in the readme of the repo) <br/>
     <img src="Darkmodepinkaddtask.png" alt="pinkAddTask" width="185" height="300"/>
     <img src="Darkmodepinkcalendar.png" alt="pinkCalendar" width="185" height="300"/>
     <img src="Darkmodepinkhomefilled.png" alt="pinkHomeFilled" width="185" height="300"/>
     <img src="Darkmodepinkon.png" alt="pinkOn" width="185" height="300"/>
     <img src="Darkmodepinktimer.png" alt="pinkTimer" width="185" height="300"/>




## Sprint Dates
February 10, 2021 to February 24, 2021

## Demo Date
February 24, 2021

## Sprint Demo
[Sprint Demo Slides](Section2Team6 Sprint 1Demo.pdf)

## Sprint Retrospective

**What were good things we did?**

The selected items from the backlog were divided fairly between team members. The two user stories we selected were divided into four subtasks each (eight subtasks in total), so each member was assigned two tasks to focus on. This was an effective workload, as we were able to finish our tasks right on time. The team also added more subtasks to user stories throughout the sprint as part of the backlog refinement. To continue the equal division of tasks between team members, any team member who has completed their tasks/testing would begin contributing to the new subtasks. 

Each team member was able to effectively manage their time during meetings and when working independently. We knew that we had less than a week to complete this sprint, so we only chose a few user stories to complete. Additionally, as some of the members in this team were new to android programming, we were conservative when deciding which user stories to execute in this sprint. All of the above allowed our team to complete our sprint goals and user stories on time. In the end, we had enough time left over to merge our individual code contributions, as well as coordinate and practice our sprint demo

Throughout the sprint, team members communicated effectively to ensure any issues that arose were mitigated. This allowed us to ensure everyone was able to complete their tasks in a timely manner, and stay on track with the rest of the team. For example, when one team member had issues with running the android emulator, their tasks were redistributed to another member that could complete it, and they were assigned a larger part of the presentation.    


**What could we have done better?**

One of the things that we could have done better in future sprints was how we test our application. In this sprint, our team tested our system on an android studio emulator. However, based on the recommendations from the Professors and the TAs, we also plan on testing using different devices. Two of our team members have android devices (Samsung Galaxy Edge 7 and Samsung Galaxy S10), hence, our team will be testing mostly on these devices in addition to the android studio emulator. Additionally,  our team will also reach out to friends and family for other devices to test our application on. The reason for this is because every phone device has a different size and aspect ratio; it is very important that our application looks good on every device it is used on.

Another thing that we can do better in the next sprint is correctly estimating the velocity of the user stories. In this sprint, our time estimate about the technical story (watching youtube videos to learn more about android development) was accurate. However, the other two user stories’ actual time needed and time estimates differed. For one of our user stories (default color change), we estimated a total of two hours between two developers. However, this user story took us a bit longer; a total of four hours between two developers. Similarly, in another user story (related links section), we estimated a total of three hours, but it only took us two hours to complete. So it is evident that we need to improve our velocity/time estimations for future sprints. At the end of the sprint, the team discussed why our estimations were not accurate. Firstly, the reason why our estimates were not accurate was that this is our team’s first sprint and we were starting to get familiarized with the code base as well as the functionality of the application. Secondly, we do not know the coding speed of every team member and how long it would take them to complete a coding task. Finally, for this particular sprint's user stories, we thought the backend would take longer to complete than the front-end coding. However, we did not take into account that when we are changing the front end we have to make sure that every screen is changed as well; hence the default color change user story took a bit longer than expected. Additionally, in future sprints, we should also factor in the time required to test and merge the code.


**What are concrete ideas about how we could improve in the future?** 

One of the ways we could improve in future sprints is by merging sooner. This is so that if there are any conflicts we could resolve them quicker. Also, committing more frequently when completing stories is something to improve on so everything is well documented and the changes in the code are easy to see. Having code reviews would also help improve our knowledge of the code and the features we are adding. Additionally, the team should improve the names of the code commits; the commits should be more descriptive.

We could use better colour coordination so that the app is more accessible for those with vision impairments. This could be easily remedied by looking into colour themes that are easier for people with different levels of colour blindness to view. As a team, we could test this by using different accessibility colour filters on our emulator when testing.  

Our sprint velocity ended up being very close to the estimated time, and we finished all our deliverables with just enough time left before the deadline. However, in the future, it would be optimal to leave some more buffer time before the final due date. Although we did complete all user stories and had enough time to edit and clean everything up, in the future this buffer room would be better just so the team has some breathing room. This allows for us to not have to rush anything and causes less stress. Additionally, this allows for extra time in the case of any unforeseen circumstances. 


## Sprint 1 IARs
- [Daniel's IAR]()
- [Gevin's IAR](Sprint_1_IAR_Gevin.pdf)
- [Kaitlyn's IAR](CIS3760_IAR_Kaitlyn.pdf)
- [Nareshri's IAR](CIS3760_IAR_Nareshri_Sprint1.pdf)

## Issues with Code
- Original Code is not commented properly. This makes it difficult to understand and add to the application. Our team will continue to add proper comments to the original code as well as the new code.

## Scrum Meeting Notes
- **Meeting 1:**
  - Date: Feb 15, 2021
  - Participants: Gevin, Daniel, Kaitlyn, Nareshri
  - Team discussed information from the project manual about sprint 1
  - Team also chose which user stories or tech stories we will be implementing in sprint 1
  - Team discussed divided the user stories/tech stories into smaller tasks
  - Team chose which tasks they were going to complete in sprint 1
  - Team described when the user stories/tech stories will be considered as complete.
   - Team described how to demonstrate the user story upon completion
  - Goals to be completed before next scrum meeting:
    - Some work to be done on the user stories/tasks
    - Update wiki with preliminary information that was talked about during the meeting
  - What obstacles/impediments will prevent me, or our team, from meeting our sprint goal?
    - None

<br/>

- **Meeting 2:**
  - Date: Feb 17, 2021
  - Participants: Nareshri, Gevin, Daniel, Kaitlyn
  - Team discussed their progress on the tasks assigned
  - Team members coordinated with each other for tasks that depended on one another. E.g. one member will finish the front-end tasks first and then another team member will complete the backend tasks.
  - Team members discussed any issues they are currently facing and their solution e.g. original code not properly documented hence the team needs to comment code properly when refactoring the code.
  - Goals to complete before next scrum meeting
    - Aim to complete the user stories and tasks
    - Perform tests
    - Update wiki with tests as the user stories start getting completed
  - What obstacles/impediments will prevent me, or our team, from meeting our sprint goal?
    - None

<br/>

- **Meeting 3:**
  - Date: Feb 19, 2021
  - Participants: Nareshri, Kaitlyn, Gevin, Daniel
  - Team discussed their progress on the tasks assigned
    - Which tasks were Completed (Links user story was completed)
    - Which tasks still needed some works (color user story needs completing)
  - Team members began testing the user story for completion
  - Team talked about how the sprint demo is going to work
    - Made a list with all the topics to talk about during the demo
    - Divided up these topics among group members to be completed before the next meeting
  - Goals to complete before next scrum meeting:
    - Finish any tasks remaining
    - Finish Testing
    - Add information to the demo slides
    - Create a rough speech to follow for the demo
  - What obstacles/impediments will prevent me, or our team, from meeting our sprint goal?
    - A team member's computer crashed so they will need to be assigned to other work and another team member will complete any remaining tasks requiring access to the coding environment

<br/>

- **Meeting 4:**
  - Date: Feb 23, 2021
  - Participants: Daniel, Kaitlyn, Nareshri, Gevin
  - Team members finished the slides needed for the demo before this meeting
  - Team members practiced the demo and stayed within 7 mins
  - Goals to complete before next scrum meeting:
    - Add any final touches to the slides
    - Practice your parts and be ready to present
    - Final touches to the wiki
  - What obstacles/impediments will prevent me, or our team, from meeting our sprint goal?
    - None

<br/>

- **Meeting 5:**
  - Date: Feb 24, 2021
  - Participants: Daniel, Kaitlyn, Nareshri, Gevin
  - Team members completed the final touches to the slides and the wiki before the meeting
  - Team members did more practicing for the demo (now with the emulator instead of screenshots)
  - Goals before next scrum meeting:
    - Look over next sprint requirements from the project manual
    - Sprint retrospective and IARs due
  - What obstacles/impediments will prevent me, or our team, from meeting our sprint goal?
    - None



