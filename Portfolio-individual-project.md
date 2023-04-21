Welcome to my portfolio for semester 3 software! This is page will have all content related to the Individual project.

Note, around the end of this semester this portfolio will be moved to a website format, it's content will remain the same but the content will be removed from github.


## idea

For my individual project I wanted to make use of the NASA Api's to display data about asteroids, space events, CME'S, NEO's etc. Since I already tried semester 3 once before, I did have a headstart about thinking of an idea for my project and wanted to make something that I was excited for and think could show everything that needed to be shown this semester.

### First steps

At the start I had a lot of ideas in my head of how to start out but began with writing up documentation, as I automatically assumed I had to make analysis and design documents again. However the second day I descoverd that, I didn't. Well I didn't have to make documentation unless I thought that I would be useful. That's why I only decided to make some basic user stories and put them on my github for now, and start coding straight a way to get a better understanding of what I was dealing with.  

Here you can find a list of my user stories:https://github.com/users/Coen-Donk/projects/1
NOTE: THESE USER STORIES MIGHT BE CHANGED THROUGHOUT THE SEMESTER!

I began work on a front-end as well as experimenting with the nasa API's, which thankfully went quite well. While working on the front-end I already had ideas about how I could potentially connect the front-end to the back-end while keeping loose coppeling in mind. After some searching I discovered something called web-sockets (which I would use in java). 

Here you can find my research report: https://github.com/Coen-Donk/Semester-3-software/wiki/Research-Report-Web-sockets-compared-to-API's

I decided that web-sockets were a better idea to use to connect my back-end over API's, I would still use them, but the primairy connection is web sockets. The reason being, web-sockets are something different than api's so I think this semester would be the perfect opportunity to test them out.
Another being that I'm planning on creating a visual model on my front-end (something like an asteroid rotating), this means that it requires a constant stream of data, aka it has to be continously updated. 

You can see a basic overview of my connection plan here: 
https://github.com/Coen-Donk/Semester-3-software/blob/Development/Diagrams/One%20pager%20set-up%20IP.PNG

Since I already had a stand-alone front-end that works, I decided to host that one seperately. This way I can already make a beginning on the CI/CD integration, which is also one of my learning outcomes.

The link to my website is: https://vue-space-lb8g42a1u-coendonk.vercel.app/
NOTE: THIS LINK MAY CHANGE!

A link to my workflows with my CI integration: https://github.com/Coen-Donk/Vue-Space-App/actions

As I was working with the front-end I noticed a bit of frustration with the css. It wasn't difficult but just annoying to work with and set up for the way I want to use it, as well as time expensive. I received feedback that I should consider using the bootstrap for my vue application to set up my front-end quicker and prettier, albeit more basic. I could expand on the feature that I want to look better if I wish however. 

Upon attempting to install bootstrap-vue (the vue.js variant of bootstrap) I encountered a bit of trouble that cost me quite a lot of time to fix. I then decided to switch to Vuetify, a bootstrap alternative (though not the same) so that I could once again get a better and quicker start on my front-end. 

Before starting on this I overheard something about ORM functionality being necessary this semester. To prove that I could use it and understand it, I decided to build this in a seperate prototype instead of in my main application to avoid confusion and spaghetti code of my experimentation inside the main project. 

### ORM 

ORM stands for Object-Relational Mapping. It's a technique that allows a programmer to interact with data using objects instead of hard coding it. With ORM tables are defined by the classes you write, and then you use said classes to read and write data to, for example, the database. The ORM handles the low-level database code and the conversion from objects to the tables in your database. Another advantage is that ORM can be used to different types of databases e.g. MySql, MySqlite and MSSql as ORM handles the translation from object to data and visa versa. For my prototype to prove it I decided to use MySqlite as it's a server-less database and is self-contained. 

The ORM console (My prototype) [Can be viewed here](https://github.com/Coen-Donk/Semester-3-software/tree/Development/Practice%20Projects/ORM/ORM%20Console) My API that uses ORM to store account information can be viewed [here]

To better show how my application would work and how it would look like in a perfect scenario, I designed some architectural diagrams and wireframes. This is both for myself as it gives me a better picture of what I'm working towards and how things would work, and it gives my stakeholders (the teachers) a better understanding what I'm working on. 

Diagrams: [Links pending]


## Re-structure 

in the beginning of this semester I designed user stories using the project tab on github (on advise from the teacher), however the user stories that I designed weren't optimal, didn't have any tasks and didn't really reflect the agile part. Because the user stories didn't have any tasks I constantly felt as if I was lagging behind and not doing enough for school, so I decided to completely re-design my planning on Trello, an app I'm more familiar with. 

Link to trello here: https://trello.com/invite/semester3software/ATTIa346bef7f44f2fa5e0a3b1a093efc731C29D0912

For now I've decided to stick with one Epic, to keep a more organized overview for myself, as well as not provide the user stories that are in the back-log tasks. 

NOTE: I consider my tasks/user stories finished when they match the DoD (Definition of done) Criterea, these can be viewed inside the Definitions row.

### Testing

Thanks to this Re-structure of my planning I noticed that I did in fact have multiple things close to finished, and could even begin testing back-end items! 
And since I already want to make a start on this learning outcome I decided to get started with this right-away to ensure that everything works correctly and that the software quality is up to date.

NOTE: For the code analysis I'm using the SonarLint standards (Provided by SonarSource), but in the future I'm planning to look into making one myself.

Unit-testing Web Socket: https://github.com/Coen-Donk/Semester-3-software/tree/Development/Official-Projects/Web-Socket%20back-end/Web-Socket%20back-end/src/test/java

UI-Testing: (https://github.com/Coen-Donk/Vue-Space-App/blob/Development/cypress/e2e/integration/ButtonTest.cy.js)
Right now it's just a button test, however I am planning to add more UI test in the future. 

Code analysis: ![](https://github.com/Coen-Donk/Semester-3-software/blob/Development/Documentation/Images/Code%20Analysis%20Snippet%201.PNG)

### First grade

At this point I wanted to know where I stood in terms of my learning outcomes and what I still had to do for them, so I showed my portfolio to Jean-Paul and received feedback on it, to my surprise I had almost all of my learning outcomes on beginning, excluding two who are on Orienting (two learning outcomes were graded by samuel).

I also asked feedback from samuel to figure out what I still had to do for my cultural differences and for my agile learning outcome. The agile report I had written was good enough, I just had to incorperate how we implemented it in our group project. I also had to update my culteral differences report, and for ethics I had to have a look at the GP course.

For learning outcome 6, I still had a lot to do. The advice I received is that I had to show it in my group project, but I still want to make as much progress as possible in my individual project.

I thus designed a wireframe to both better show this learning outcome, and help myself better understand a second page I'm planning to make for my site.
 ![](https://github.com/Coen-Donk/Semester-3-software/blob/Development/Documentation/Images/Wireframe%20AsteroidPage.PNG)

I decided to continue doing it this way after feedback from Jean-Paul. I had another design in mind where the page would switch to ther asteroid once it's clicked on, but his feedback (as a stakeholder/user) stated that he actually preferred this design I made right now.

### Prototyping 

After questions on the learning outcomes, I discovered that I have to put more mind to user experience testing and usability testing. To better show this learning outcome, I decided to expand on the wire frame I made previously and create a prototype from it (Adding the home-page to it as well). I'm planning to use this to perform user testing with teachers and other users as well as usability testing.  

![image](https://user-images.githubusercontent.com/78910701/233576076-9af167f6-b1e0-48ef-806b-75137275b0ec.png)
