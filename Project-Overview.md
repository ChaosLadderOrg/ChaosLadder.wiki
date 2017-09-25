# Welcome to the ChaosLadder wiki!

## What is Chaos Ladder?
This project will allow the League of Legends user base to be able to participate in additional tournaments and ranked ladders outside of those found within the game. The web service is aimed towards the competitive aspects of game and specifically the users who have in interest in such competitive match-ups. The incentive for people to utilize the service will be based on their interest in the way we have created our tournament system. The system sets up two users of equal skill levels against each other every week. The results of their next five games are tracked, with the holder of the best result being dubbed the winner. 

Every victory in such a match-up earns the winner a victory point allows them to rise up in the tournament ladder. At the end of the tournament season, the best performing users get rewarded for doing well. Their rewards are dependant on the Tournament type, with the two types being free and paid. This aspect will allow users to be able to receive better rewards and incentives to keep utilizing our service.

## How far along is the project now?
ChaosLadder is now entering it's second development phase! From here on out, we will be upgrading the existing code to utilize MeteorJS, which means that we will be dumping ExpressJS and our current setup. Furthermore, we will be utilizing the League of Legends API directly without a Wrapper. Front-end is planned to be created with ReactJS + SCSS. Mongo will continue to be utilized for data storage. For more info, please read the roadmap below:

## Roadmap
* Creation of direct API calls to the League of Legends API so we can draw the data we need.
* Creation of a structured MeteorJS project and integration with our fixed code.
* Creation of ReactJS + SCSS front-end to present the data we currently have.
* Expansion of core functionality and implementation of other planned features.

## Ideas for the future
Progressing past the initial prototyping phase, we envision the application including every victory is tracked by the system, ranking the user in an overall leaderboard, which allows users to compete for fame and glory. As the application expands post-prototype, users will be able to unlock special goodies and other rewards which can be used within the application (icons, stickers, etc.). The leaderboard is going to be reset every League of Legends Season, with the top 25 players earning various rewards.

As the project scales, we are planning for the implementation of two forms of tournaments and leaderboards. One of these tournament ladders will be free and available to all users, while the other one is only available to users willing to pay a match entry fee.  

**Free Tournament:** Users are able to participate in this tournament ladder without paying an entrance fee. Users are then matched against other users within this category.

**Paid Tournament:** Users have to pay a fee of $3 per match-up per person. After payment, they are matched with a player who has also paid. After the week passes, the winner receives $5 back. Their wins and losses are tracked within the paid ladder, which at the end of the season delivers significantly larger rewards than the free ladder.

