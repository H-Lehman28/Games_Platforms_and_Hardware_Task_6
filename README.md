# Games_Platforms_and_Hardware_Task_6

**Student Name:** Harry Lehman

**Student ID:** 2407002

For this task I was instructed to develop and build a project for the SteamDeck hardware and SteamOS ecosystem. For this project, I was able to take a project from a previous task, expand upon it and optimise it for the SteamDeck. The project I used was the project for mobile devices.

Since I was using a previous project as a base, my first task was to expand upon it by adding a new gameplay system or mechanic. The new mechanic I decided to implement was the ability to interact with and talk to an NPC. The first step was taking the NPC model I had from the mobile project and converting it into a blueprint. I decided to name the NPC Greg, as it was the first name that came to my head.  
<img src="https://file.garden/al1RhDmrxi0o9o3H/Screenshot%202026-12-03%20214849.png" alt="Screenshot%202026-12-03%20214849" border="0"></a>  
After creating the blueprint for Greg, I added a sphere collider around him. I then added blueprints in the event graph that would check for when the player is within the sphere collider. When the player enters the sphere collision, the Greg variable in the player character is set to true, and when they exit the sphere the variable is set to false.  
<img src="https://file.garden/al1RhDmrxi0o9o3H/Screenshot%202026-12-03%20220045.png" alt="Screenshot%202026-12-03%20220045" border="0"></a>  

The next step after this was to create an input action for interacting. I simply created an IA_Interact action and added it to the default input mapping context. Since another part of this task was to create function for the SteamDeck's special back buttons (L4, R4, L5 & R5), I decided to map this action to the Steam Back Left and Back Right buttons, as well as the E key for testing on PC.  
<img src="https://file.garden/al1RhDmrxi0o9o3H/Screenshot%202026-12-03%20220750.png" alt="Screenshot%202026-12-03%20220750" border="0"></a>  

After creating the input mapping context, I added a text box to the game's UI. The text box would appear blank in game, and would display the text stored int the player character's Greg Text variable.
<img src="https://file.garden/al1RhDmrxi0o9o3H/Screenshot%202026-12-03%20220610.png" alt="Screenshot%202026-12-03%20220610" border="0"></a>  
<img src="https://file.garden/al1RhDmrxi0o9o3H/Screenshot%202026-12-03%20220649.png" alt="Screenshot%202026-12-03%20220649" border="0"></a>  

After creating the UI, I added fuctionality to the interact action in the player character blueprint. When the interact action is triggered, a branch will check if the Greg variable is true or false. If it is true, and the player is within range of Greg, the Greg Text varaible will be updated to Greg's dialogue, before returning to blank after three seconds. In the UI, this will have Greg's dialogue display for three seconds before dissapearing after the player interacts with him.
<img src="https://file.garden/al1RhDmrxi0o9o3H/Screenshot%202026-12-03%20220849.png" alt="Screenshot%202026-12-03%20220849" border="0"></a>  

After implementing the new mechanic, I made a build of the game and tested it on the SteamDeck. The game ran well on SteamDeck with no noticable issues, although the functions mapped to the back buttons didn't work initially. I managed to work around this my manually mapping the back buttons to the interact command within the Steam settings.

Video of game running on SteamDeck: https://file.garden/al1RhDmrxi0o9o3H/IMG_4796.mov