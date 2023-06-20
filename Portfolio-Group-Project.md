This is the page for all content related to the group project! 

## idea

For the group project we were allowed to choose between three different projects, but the PO of these projects were the same: Rik Waelen and Kay Nelissen from Conclusion Mediaan.

We decided to choose for  the Sports Competition Application
For a detailed explanation about this project, please see: [sports-competition.docx](https://github.com/Coen-Donk/Semester-3-software/files/10940624/sports-competition.docx)

### First steps

For this project, we wanted to set everything up first, in so called sprint 0. This way when we start sprint 1 we could properly start everything and get straight to work. Unlike where I personally always set up the planning (Trello), we decided to make use of a planner that Microsoft provides. Dev.azure. In here we set up our backlog (not the user stories yet), we also made a planning for how many sprints we wanted to have and the dates of the presentations. Lastly we discussed how we would set up the classes as well as designed a context diagram, these designs weren't final however and were just sketches on how we might design it.

Before the presentations, we also planned meetings during the sprints to discuss our direction as well as refine the user stories, order them based on priority, etc. 
During the first refinement session we realized that we still had a lot to do, as we did have the user stories, but these weren't finished (no acceptance criterea), and other tasks (Setting up Live front-end, back-end, database) weren't very clear. During the refinement session we were able to clear up what these tasks entailed and how difficult they might be, with planning a spike for the database. We decided to leave the user stories for another refinement sesssion and for now focus on setting up the front-end and back-end. While we only had two tasks, this was done to better manage expectance, to not risk planning in more tasks than we could handle.

This went well, as we managed to set up the Front-end on Vercel, and a back-end hosting on Microsoft Azure. I also found a way to host a database that wasn't expensive, but the catch was that it wasn't very big, only having 5MB. 

I thought that if we only put dummy data on the live database, but the actual (constantly changing and updating) data will be hosted locally. This way we can show the application working with data, but we won't risk it being too much for the database to handle.

### Sprint 1

After a refinement session we received from the client the question to finish up the Front-end environment, back-end environment, database environment and set up a google login. This didn't have to look good, just that it worked. 

As we already had most tasks (aside from the google login) finished, but had only 1 and half days left, our group decided it would be best to put me and jaimy on the google login and let the others focus on other tasks (In specific Tim and Ard were planning on making a UI Sketch and Marijn and Burak would finish setting up the environments) The login function wasn't super difficult, however to keep it secure I wanted to also set up a demo back-end so that I wouldn't convert a JWT-token inside the front-end. 

### Ending of Sprint 1

Before I could finish this (as I had to switch over to my individual project), it was already time for the project delivery. The project delivery sadly didn't go as well as we had hoped as we didn't have all tasks finished, and we made a UI sketch that the client didn't ask for and wasn't informed of. After the presentation we discussed with our client what we should do for the next sprint and came to the conclusion that we should finish the following: Finish google-login (was almost complete), Allow the user to create a new match, and let the user update the live score. 

### Sprint 2

For the login function I only had to connect the back-end and the front-end now. I looked a bit into extra security, as I was now sending over the JWT-token in an API-link which could allow for people to steal information. However due to time-constraints and other user stories having to get finished as well, I decided to finish this another time.

For this sprint I would start working on the Live Point system, which I already explored a bit last sprint together with Jaimy. To better manage the task, the group decided to split it up into the actual saving of the new points, as well as the updating of the points on the front-end. I was responsible for managing the updating of the points on the back-end. 

however before we began working on our tasks seperately we overheard that we had to provide a burn-down chart at the end of this semester, which is a graph that shows the progress of work over an iteration. This wasn't too much trouble but we now had to estimate how many hours were left until we finished a certain task.

![image](https://user-images.githubusercontent.com/78910701/231408787-38f0a436-25cb-483e-8b0f-441c4ce42fe7.png)

The coding itself didn't take too long, however I noticed that for the mysql link, we made use of a link inside the class instead of a global link. before I made any changes to the way we use this I first asked the rest of the group what their thoughts were (so I wouldn't change their code unintentionally). After a discussion we decided that I'd create a global class that would contain the connectionstring and perhaps other variables so we wouldn't have many links all over the application that we'd have to change. 

![image](https://user-images.githubusercontent.com/78910701/231408326-173ce552-c0dc-4c7b-b190-ca0b402c0d29.png)

### Ending of sprint 2

For the project delivery of sprint 2, I initially didn't have much faith in our delivery. We didn't have any user stories (aside from the log in user story) completely finished. We thus designed the presentation with putting the focus on the fact that we we're quite far with the user stories, just didn't have them finished. 

Surprising the feedback was quite positive, as Kaj stated that it's normal for the group to not have a good estimate of how many story points they can handle each sprint.

On our deliverable of what we could show, Kaj didn't agree with our design of having static buttons at the top of the page, and instead suggested that we'd use the hamburger design pattern to make it easier for a user to navigate throughout the application. We also received the advise to devise tests for each user story, to ensure that anything that got shown was thoroughly tested and in qood quality. 


### Sprint 3

For sprint 3 we continued our work on the user stories we were assigned, but made it clear to ourselfs that we had to finish the user stories we already were tasked with the previous sprint, Live score and Nieuwe wedstrijd. 

Before I continued with the task I was assigned to, I first set up the tests for the API. As there was only my login function, I was the only one responsible for now. The current API wasn't designed very well, as we accessed the Database straight from the main controller which isn't good practice. I thus created a DAL layer in which the database is now accessed. This also allowed me to create tests that used a mock-up database, while the main application continued to use the actual database. 

I was tasked together with Marijn to finish up the Live score part, but quickly encountered a problem where I didn't know how to properly load the current logged in user's email from the JWT token. Eventually I overheard the others were working with something called "local storage" which fixed my problem completely, and together with marijn we managed to finish our task before the end of the sprint.

### Ending of sprint 3 

Sadly, I was only available for the actual presentation of the ending, but not the feedback due to having to leave for an internship meeting. Nonetheless we almost finished everything for this sprint, excluding the "nieuwe wedstrijd" user story which had one task left. 


### Sprint 4

For sprint four we received two new user stories: "Vast stellen score" and "Score". We also noticed that there were a lot of bugs litered across the application, and couldn't keep ignoring them. Which is why we decided to first fix all the bugs we encountered and then move on to the tasks. As I wasn't at the end of sprint 3, I wasn't assigned to this task. 

Instead I was assigned together with marijn to create a dashboard, which gave an overview of all active matches. Because of some confusion we both ended up working on the exact same task, but through sheer luck I only finished the UI design, and marijn finished the back-end part. 

Thankfully, we didn't spend a lot of time in connecting these two together. The only thing we didn't manage to complete in time was the live updating of the page.

### Ending of sprint 4

Despite our success with the task, the ending of this sprint didn't go that well. Ard and Jaimy left this sprint due to other issues. But ard, despite saying that he'd finish all the bugs and some other tasks, didn't do anything the sprint and just left. One of these bugfixes included showing all pages which meant that we couldn't fully present our presentation which was quite unfortunate.

### Sprint 5

This was the final sprint, and thus we only received two tasks this sprint: the rating user story, and the request that it was possible to complete a match. Start it, play it and finish it, without any bugs. It didn't matter if it didn't look right, as long as it was possible.

Me and marijn were responsible for the rating user story, and burak and Tim would complete the left over tasks of the other user stories (Which were just a couple tasks)

A problem we ran into however was that for the completion of the match, we encountered quite a lot of bugs, and even some weird bugs which took quite some time to fix. Nonetheless we managed to complete this sprint quite easily and with no other problems. The demo itself on the company and with samuel also went quite well, and the only thing I felt is that if we had the spirit of this sprint, we could've made a much better application than we did. Nonetheless I still learned a lot this group project.

***

### My contributions to the project:

Google-login:

I designed and implemented the google-login system which the client requested at the beginning of the sprint. Please see [sprint 1](https://github.com/Coen-Donk/Semester-3-software/wiki/Portfolio-Group-Project#sprint-1) for more details. Below you can also see a code snippet of the login function. 

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/66149afb-475b-4d98-be94-bfd62b25f3fa)

First back-end:

I also created the first version of the api (not deploying it) that we eventually used for the definitive api. I created it to finish the google-login function. Please see [sprint 1](https://github.com/Coen-Donk/Semester-3-software/wiki/Portfolio-Group-Project#sprint-1) for more details. for more details. Below you can also see a code snippet of the login function in the back-end. 

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/2684bb79-8c02-4c5f-ac46-75958024ba34)


Live-score back-end. 

I was responsible for designing the back-end for the live-score which was eventually combined with Marijn's front-end. Please see [sprint 2](https://github.com/Coen-Donk/Semester-3-software/wiki/Portfolio-Group-Project#sprint-2) for more details. Below you can also see a code snippet of the Live-score function. 

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/0e0dbbb9-5eef-4e8d-b7e2-cf6254b407d1)

First set up of back-end tests. 
I was responsible for desigining the first tests for the back-end, future tests were designed by multiple people. please see [sprint 3](https://github.com/Coen-Donk/Semester-3-software/wiki/Portfolio-Group-Project#sprint-3) for more details. Below you can see a code snippet of the tests. 

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/e22c2d6b-0f32-490a-8ea9-f11c1023399f)

Together with Marijn I was responsible for setting up the dashboard to show the active matches. [please see sprint 4](https://github.com/Coen-Donk/Semester-3-software/wiki/Portfolio-Group-Project#sprint-4) for more details. Below you can see a code snippet of the HTML and an image of the first draft for the Active matches.

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/ef163cc2-30f0-48f3-8a12-ba471acf565f)

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/08ee087f-134e-416b-8e6f-fbd9f493ec92)


Together with Marijn I ws responsible for setting up the rating system for the matches, both winner and loser. As this was the last task left we had, we had to sadly work together since every task had to be made in the same file. I assisted marijn in thinking of ways to properly integrate the saving of the rating with the database, but Marijn created the Case system as seen below. 

![image](https://github.com/Coen-Donk/Semester-3-software/assets/78910701/02e110e9-7e51-4abc-802f-7cae5cbb6e91)

