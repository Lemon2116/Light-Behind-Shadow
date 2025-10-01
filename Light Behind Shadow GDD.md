# **General Information**

### **Working Title**  

Light Behind Shadow-有光

### **Current status**  

Original Stage: deciding on the basic forms, artistic styles, and script creation. 

Workflow: Initial design documentation created. 

### **Concept Statement** 

In the colorless world, a small ball emerged from the chaos. Silent, colorless, and without light, there was only pitch blackness and a lamp in hand, which could illuminate a small patch of ground. You could only walk, wandering in this maze, hoping to find the exit that might or might not exist.

### **Unique Selling Point**

The visual transfer is achieved through simple colors (black, white, grey), combined with spatial transformation. Creating an exploration and transitioning between 2 worlds/emotions to impress players

### **Key Moments** 

The players will first be displaced in the entire colorless world (grey). There is nothing, and they will find 3 ways surrounded by walls and can only move in one direction. There is a slight visibility around, but not enough for them to walk freely. 

Major victory: (follow the small hints (arrows/little dots) along the path) found the flashlight, and visibility was enlarged. The world began to have black/white.

Continue finding hints/paths, reach a special wall -- colored? 

Then, when they turned around, the world's color turned upside down-- the path changed as well, and they found new paths appeared--the hope of getting out. 


# **Design Details**

**Current Target Platform**: PC

**Game Engine**: Unity

### **Player objectives and progression**

The player will operate the small ball that was put into this world. The instruction is "WASD" to move. When they tried to move and encountered the walls, they would know that it was a maze-like world. As they walk along, the flashlight will light up, and players chase the light intentionally. This is the first goal. Then, the exit will be lighted (flickered then dimmed), indicating that they should go there. However, the maze is completely blocked in that way. They must find the "Wall of Reversal" to go to the back world, which has a unique way to the exit. They also need to find another reversal wall since exits only exist in the surface world. 

When reaching the exit, they won. 

### Game world  

TBD

### User Interface (later need)

 //• Specifics of all needed control schemes (selection, activation, radial or context menu  use, tapping, dragging, etc.), ensuring that these are consistent across the game  • Screen flow mockups: each screen/menu in full functional detail (wireframe, no art),  showing the player’s flow through all aspects of the game.  • Mockups for on-screen controls (with links to individual features and systems)  • Help system details  • Game options: audio, visual, game save, etc.

### Art, sound, and music  

#### Art

Character Design: a ball that looks like slime.

Flashlight Design: One icon appeared in the first episode. 

Environment Design: Completely black, white, and grey with various gradients if needed. 

Surface: No lighting: grey everywhere; With lighting: paths are white, walls are light grey

Back: No lighting: grey everywhere; With lighting: paths are black, walls are dark grey; 

Both: a tint visibility around the player as Initial visibility. 

#### Sound & Music (later)

(This section contains high-level information and examples about the visual and auditory style  for the game, as well as links to more specific information.  The high-level information here includes reference and concept art (and where possible, music)  to give the reader an idea of the visual style and tone for the game. Reference art may be taken  from movies, books, other games, etc., so long as it is not used in the game in any way. Concept  art (if any) must be original to the game. This art gives the reader a clear idea of the  environments, characters, opponents, objects, major locations, key events, user interface, etc.  in the game.  A separated (linked) doc, usually in the form of a spreadsheet, delineates all known art and  sound assets that are needed for the game. This includes all user interface assets, animations,  environments, characters, etc, in complete detail. )

### MVP Systems and Features  

***Placeholder Sheet****:*

|**Object**|**Placeholder**|
|:----|:----|
|Character|%|
|Wall|#|
|Path|" " |
|Hint|--|
|Flashlight|&&|

***Character***: 

5 forms: normal, up, down, left, right when representing walking orientation. 

![Character Img](img_GDD/chara.jpg "Character Very Sketch Sketch")

***Environment***:

Unit = 1 maze block

**Maze**

**Normal**: a rectangular space filled with dark grey, with 0.5 units of visibility (color same as surface/backwall_grey). 

**Surface**: white maze framing & path; surfacewall_grey.

**Back**: black maze framing & path; backwall_grey.

![SurfaceBack Img](img_GDD/surfaceBack.jpg "Environment Very Sketch Sketch")

**Flashlight**

Provide a radius of 2 units of visibility (2 maze blocks)

Blocked by the maze frame


//All major features such as character creation, crafting, combat, dialog, etc., including  areas for monetization (if any), and specific puzzles or similar  o Intent, the “why” behind the feature  o The moment-by-moment gameplay for each feature or system  o The monetization aspects of each system or feature (if applicable)  o Lots of pictures and diagrams – give the reader the feel for the feature or system  o Links to technical docs for programmer consumption   Math, data structures, format of external data docs   Naming schemes for external directories and files  o Break down into Epics and User Stories for implementation  • Include a description of the UI for each (with links back to the main UI section)

### Game Objects 

NPC (later levels): give out requests in the maze--find their friend/tool/... to create more tasks in the maze & supplement the background story

Lost Spirits (later levels): the wandering spirits of those who did not go out of the maze. (lost spirits)

### Tools  

Maze creation: PyxelEdit

Character design: Procreate

Layout and algorithm: Unity, C#, C++

### Technical documentation  

**Environment:**

Maze Construction

Data structure: 2 Tilemaps (surface/back) storage

Risk: state changing & storage conflict? The smoothness of the connection between 2 maps. 


**Coloring:**

black [#000000] 

white [#FFFFFF]

env_grey (dark) [#A9A9A9]

backwall_grey (medium) [#808080]

surfacewall_grey (light) [#D3D3D3]


**2D Algorithm:**

The color inversion of the flashlight beam. 

The scale & diffusion rendering

Risk: TBD

### Unresolved Questions 

TBD




