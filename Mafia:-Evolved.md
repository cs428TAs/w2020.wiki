## Deliverables
* [Organization Chart and Role Requirements](https://github.com/cs428TAs/w2020/wiki/Organization-Chart-and-Role-Requirements)
* [Requirements](https://docs.google.com/document/d/1v0BYaeOZHyZywO3pJdqbarLdDKW6qn-ji6yHBi7Lu8E/edit?usp=sharing)


## Weekly Status Reports
* [1-25-2020](https://docs.google.com/spreadsheets/d/1AFia2iAX09HGT9G0eTkAUpM78vEjfR9vG4lgmPfLW58/edit?usp=sharing)


## Team Members
Name | Email | Github                                                 
-----------------------|---------------------------------------------------------|----------------------------
Connor Christopherson   |                | connorchristopherson
Emma Hunt   |          | emma-hunt
Rocky Evans   |            | roscoeevans
Jason Anderson   | JasonKurtAnderson@gmail.com             | JKurtAnderson
Chantel Prows   |              | chantelprows
Francois Mahieu   |                | franmah
Zack Alger   |                | A7GER

### Game
The game is similar to the well known game "Mafia". Some of you may know it as werewolf.

It can be played with any number of people larger than 2.

## How it's played (oversimplified):
We're basing the game loosely off of [One Night: Ultimate Werewolf](https://www.fgbradleys.com/rules/rules2/OneNightUltimateWerewolf-rules.pdf). Roles are passed out to each player in the game (Werewolves, troublemakers, seers, etc). There are always three leftover roles that are left in the middle (Ex: if you are playing with 5 people, there will be 8 active roles). This is normally when the players would close their eyes and a narrator would awaken one role at a time so that they can do their action. (EX: the troublemaker switches the cards of two players, the seer can look at one player's role, or two of the unused roles in the middle). After all the players have executed their role, then everyone "wakes up" and has 5 minutes to discuss who they think the werewolf(s) is. If a players role was switched during the night, that role is your new role, however no one is able to check to see if their role was switched after waking up. If a werewolf is voted out at the end of the round, the civs win. If a civ is voted out, then the wolves win.

## Problems that an app would be able to fix for the game:
**1. Faster and Easier.** Players would no longer have to close their eyes while a narrator tells them when to wake up and what to do. Everything would be handled by the app. All players have the game on their phone thus making the process faster and more discreet. (EX: There would be some visual representation of all the players on your phone screen. In order for the seer to reveal someones role, they would just tap that persons name, the app would show the role, and then automatically move on). Additionally the voting at the end of the round would be through the app as well, forcing you to vote at the end of 5 minutes thus making sure the rounds don't last too long.

**2. No cheating.** In the normal game, even if you aren't trying to cheat, it's really easy to hear someone shuffling cards around during the night. Through the app no one would have to shuffle things around physically, it would all be digital.

**3. No setup.** Normally you would need papers with all the roles to hand out. You would make them, hand them out, and collect them in between each game. With an app it would be easier and faster to set up.

One of the fun things about the game are the different roles. There are unlimited possibilities with how you can have fun with it, and players can customize the experience by choosing what roles they want to be active in their game.

## Architecture

* We'll have a client/server model, allowing multiple devices to login, create, and join games.
* The front-end will be built with Flutter.
* The server will be managed through AWS.
* The back-end logic will be built using Java.


## Minimum Viable Product

A user should be able to create a game or join an existing game. The game will be playable with 5 simple roles. Similar to Jackbox games, users are expected to be in the same room together while playing, so there will be no chat or communication features in the game itself. On the app, in the game, users can see their role, see what other roles are in play, they may take role-actions during the night, and at the end of the day, users can vote using the app.

## Stretch Features

* Users can mark other players according to suspected roles, for personal use 
* Ability to select which roles exist in a created game
* Additional roles
* Artwork and Icons
