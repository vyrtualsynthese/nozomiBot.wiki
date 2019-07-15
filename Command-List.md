Here you'll find all informations about the commands supported by the bot and how they work.

## General Commands
| Command | Description | Command exemple | Command Response Exemple |
| ------- |------------ | --------------- | ------------------------ |
| !command list    | Says all commands supported by the bot            | | command list, echo, toto |
| !command list static | Says the custom commands supported by the bot | | coucou, toto, yolo |
| !command create [name] [response] | Create/update a static commande [name] which displays the [response] | !command create about "This is my about." | Nouvelle commande custom ajoutée : about. |
| !command remove [name] | Removes the custom command [name]           | !command remove about | La commande "about" a été supprimée. |
| !uptime          | Says the uptime of the current stream session     | | 138 minutes |
| !playtime        | Says the uptime for the current game              | | Joue depuis 57 minutes sur Hearthstone |
| !title           | Says the title of the stream + the played game name | | My awesome stream sur League of Legends |
| !game            | Says the name of the played game                    | | Hearthstone |
| !last [username] | Says the datetime when the viewer [username] has come | !last ashuvidz | La dernière fois que ashuvidz est venu était le 5 juin 2018 à 20:41 |
| !random [integer greater than 1] | Says a random number between 1 and [integer] | !random 100 | 98 |
| !echo [message]  | Says the [message]                                  | !echo hello world! | hello world! |
| !users           | Says the list of viewers connected                  | | ioni14, ashuvidz |
| !mods            | Says the list of moderators connected               | | aoinozomibot, awesomemodo |
| !follows check [username] | Verify if the user is a follower           | | Toto is following the channel |
