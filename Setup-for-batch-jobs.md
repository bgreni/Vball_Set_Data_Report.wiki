# But what if I just want to run through a bunch of files in one go?
Lucky you! I added support for that, all you have to do is setup you file structure in the defined way.

1. First create a folder named Game_Stats/ in the same directory as the program files
2. Then for every game data file create a folder called whatever you wish, eg. "Game-1-2019/"
3. Put the csv file for that game in the folder and make sure it has the same name as the folder

Once you've done that, run the script with the tag "--allGames" and the program will search through all of the folders and run through each of them, including creating one of all the games together. Currently the program will spawn a new process for each of the games to increase, which will obviously scale horrifically but I'll get to that later. 