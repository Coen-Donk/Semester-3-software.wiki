Welcome to my portfolio for semester 3 software! This is page will have all content related to the Individual project.

Note, around the end of this semester this portfolio will be moved to a website format, it's content will remain the same but the content will be removed from github.


## idea

For my individual project I wanted to make use of the NASA Api's to display data about asteroids, space events, CME'S, NEO's etc. Since I already tried semester 3 once before, I did have a headstart about thinking of an idea for my project and wanted to make something that I was excited for and think could show everything that needed to be shown this semester.

### First steps

At the start I had a lot of ideas in my head of how to start out but began with writing up documentation, as I automatically assumed I had to make analysis and design documents again. However the second day I descoverd that, I didn't. Well I didn't have to make documentation unless I thought that I would be useful. That's why I only decided to make some basic user stories and put them on my github, 

Here you can find a list of my user stories:https://github.com/users/Coen-Donk/projects/1
NOTE: THESE USER STORIES MIGHT BE CHANGED THROUGHOUT THE SEMESTER!

 so that I could immediately start with experimenting with my code.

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


