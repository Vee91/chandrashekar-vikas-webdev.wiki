In this project, I am making a website which helps players of a very popular online game - League of Legends. As of today this game has 133 characters that a player can control in game. Every game has 5 players matched against 5 other players. Each match up is different in the sense every character when played against another is played differently.

This website helps new and lower level players by giving them tips and tricks on how to play different match ups. After a game a player who is already registered can go on the website and add tips for other players. Other players can upvote or downvote a tip based on if they like it or not. Different match ups can be searched on the website for ex character A vs character B and tips can be seen before going into game.


Problem statement: Many lower level players do not have enough knowledge about how to play different match ups or what items to purchase. This game has grown in last 7 years that it is difficult to new players to start.


Solution: On this website a player can gain enough knowledge and try out tips given by other experienced players before going into game. Any match ups can be searched and because of the voting system players will know what will work and what won't.


Domain objects: In game characters, Matches, Tips on matches
Users: Anonymous user, Users who add tips and Users who review tips

Goals for users:
Users who add tips- After a game this user can add a tip for other players to follow.
Users who review tips - Search any match up and read tips on how to play any match up before going into game. These users can vote on the tips.

Relations:
Between users: 
A player can add tip or read a tip. If any player likes other players tips then there is an option to follow and check tips posted by that player in the future.

Between user and domain objects:
User plays a game(domain object). User controls character in game. User adds tips on website.
User can vote on tips.

Between domain objects:
Match has characters. Each match up has tips.