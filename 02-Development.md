# Development

### Packages

![Packages](https://cdn.discordapp.com/attachments/808853166358790167/840241646456012810/unknown.png)

For this assignment, I installed **Post Processsing**, **Universal RP**, **Cinemachine** and **TextMeshPro** into the project.

I never used Universal RP before, it was perfect tool to set the tone of my game. Its made working with the lights simpler.

***

### Level Layout.

The level layout has change multiple times, I originally had one long corridor, but decided to use multiple floors to break up the gameplay. 

Using teleporting code to pop player between floors.

![Origin](https://media.discordapp.net/attachments/808853166358790167/840234531239624714/unknown.png?width=676&height=676)

![Start](https://cdn.discordapp.com/attachments/808853166358790167/840233274780811324/unknown.png)

* The first floor has stairs to bottom floor and top floor.
* Player can go up to top floor at start, but is blocked by **cameras**.
* This floor mainly has **yellow keys** to allow player to understand the keys.
* There is a **blue door** that cant be opened without exploring other areas.(this is to encourage player to return to area later)
* Using the **yellow keys** gains access to **red key**, that opens up next area.

![Basement](https://media.discordapp.net/attachments/808853166358790167/840233485653508096/unknown.png)

Next Area: Uses more types of keys and doors. 
This area hold the **"PC"** player needs to use to **turn off cameras** in top floor.

![Top](https://media.discordapp.net/attachments/808853166358790167/840233346410872873/unknown.png)

Top Floor, Is blocked by **Cameras **needs a **blue key** to access last key and finish the game.
Players see this area early in game, but they cant explore.

***

### Keys & Door System

![](https://cdn.discordapp.com/attachments/808853166358790167/840228964911677450/Key.png)

Originally I had one collectable key item for the doors. But I found during some playtesting, people would bypass some areas and get kind of lost.

To fix this issues I wanted to use multiple types of Key/Door system to help guide the player. Below is the 4 different coloured keys. Show on UI.

![](https://cdn.discordapp.com/attachments/808853166358790167/840231957593849876/unknown.png)

***

### PC & Cameras

![Cam.](https://cdn.discordapp.com/attachments/808853166358790167/840240253402742857/unknown.png)

I wanted to add and interaction for the player. Using a PC and UI.

A screen would pop up when player is need PC with a click a button to turn off the cameras on the top floor.

This took far too much of my time. When I tried to implement with multiple other cameras it would fail, which was a shame. 

![UI](https://media.discordapp.net/attachments/808853166358790167/840232857121194004/unknown.png?width=720&height=400)

