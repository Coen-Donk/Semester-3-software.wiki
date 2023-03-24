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