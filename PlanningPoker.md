## Agile 

The Agile software development methodology was recommended for this project. However, due to the nature of this project &ndash; it's an extension of two previous projects (IDB 1 & IDB 2) &ndash; we were unable to completely follow through with the Agile software development methodology. For example, some of our user stories were already completed in the previous versions making it difficult to do a blind estimation of the difficulty in planning poker.    
     
However, we were able to successfully implement the new version in a Agile-like fashion for a few of the other user stories. The primary user stories that had yet to be accomplished (such as "As a user, I can navigate from individual games information pages to the games table page") had their difficulties estimated and appropriate deadlines scheduled. Additionally, because the base version was already functioning, we were able to implement the new framework Flask, in pieces.     

## Game Description
[Planning Poker](https://www.planningpoker.com/) is a tool used to guide team's through story planning in the agile development method. The team first learned about stories through Extreme Programming and Planning Poker is a way to visualize each individual's estimate of how difficult a particular story is. 

For Planning Poker is there one moderator, usually the scrum master or project manager that coordinates the team through the voting process. Our moderator was, [wangsheena](https://github.com/wangsheena). The moderator is in charge of inputting each user story in Planning Poker. Once all of the user stories are inputted and the team is all present, the game can begin.

Before each story was voted on, the moderator would give a brief explanation of the story to ensure that the details of the story were clear to everyone. Then each team member voted on how difficult the story would be to implement by selecting a card from their deck. The numbers are based off of the Fibonacci sequence and higher numbers mean a higher difficulty. 

![](http://i38.photobucket.com/albums/e131/lucyliu546/planning_poker_dash_zpswyjmsa8r.png)

## Game Results
Once each team member has voted, the votes are averaged and then rounded up to the nearest Fibonacci number. The same process is repeated for all of the user stories. Here are the results of our Planning Poker game.

![](https://camo.githubusercontent.com/24e384f2ddaa557b549ff92080adf30f198200d9/68747470733a2f2f707265766965772e6962622e636f2f684a784c42512f436170747572652e706e67)

The team agreed that these two particular stories with a score of 3 were the easiest:
* As a user, I can navigate from the Home Page to any table pages
* As a user, I can read correct information about Games/Platforms/Publishers
These two are the easiest because they only a few HTML tags. These stories received low scores also because these have already been implemented in previous versions. For example, Story 8 "As a user I can play videos on game information pages" is not different from the previous version hosted on Github and the current version using the Flask framework.

The team agreed this story was the hardest with a score of 55:
* As a developer, I can migrate static pages to python Flask. 
The team decided that this was the hardest story to implement because all team members have no previous experience with Flask. Additionally, some stories with higher estimates are not necessarily difficult, but time-consuming because we had to implement the new Flask framework for the links to work. For example, Story 5 "As a user, I can navigate from the individual information pages to the table pages" required time to update the link addresses and app.py to fit the Flask framework.

Our estimates were fairly accurate; however, because the scale of the project is so limited (only 2 weeks) the estimates should be more or less on point. 