<html>
<body>
<!--StartFragment--><h1 dir="auto">Project Title: Petopia</h1><div class="table-of-contents gl-border-1 gl-border-solid gl-text-center gl-border-default gl-mb-5">Table of contents</div><h2 dir="auto">1) Main Page</h2><p dir="auto"><strong><em>This is the design documentation for project Petopia.</em></strong></p><h3 dir="auto">Revision History</h3>
Version | Date | Author(s) | Summary of Changes
-- | -- | -- | --
1 | Oct 20th | Ade | Setting the layout for the Design Documentation
2 | Nov 6th | Isabella | Wrote the overview, objectives, and references
3 | Nov 7th | Isabella | Added the patterns
4 | Nov 9th | Thevindu | Balsamic Wireframes with descriptions added
5 | Nov 10th | Thevindu | File Formats added
  |   |   |  
  |   |   |  
  |   |   |  
  |   |   |  

<h2 dir="auto">2) Introduction</h2><h3 dir="auto">2.1 Project Overview</h3><p dir="auto">This virtual pet game, named Petopia, is a fun way for players to experience the responsibilities of pet care in a digital fashion. The goal of this game is keep four core aspects of pet well-being in-tact: health, happiness, fullness, and sleep. Players are encouraged to maintain their pet-s well-being by engaging with the pet, ensuring its well taken care of, and monitoring it status. By balancing these elements, the game promotes ongoing engagement and offers players a regarding experience of nurturing and companionship.</p><p dir="auto">As a team, we will develop this exciting game by including features that allow players to monitor and interact with their pet through a user-friendly and user-centric interface. Key design requirements include intuitive UI to track the pet's needs, visually appealing animations to enhance the pet's personality, immersive sound effects, and responsive feedback to allow the players to understand the effects of their actions towards the pet. This approach aims to create an interactive, delightful experience where players feel a sense of connection with their virtual pet, just as if it is real life!</p><h3 dir="auto">2.2 Project Objectives</h3><p dir="auto">The primary objectives of this design document and the virtual pet game project are to outline a clear, engaging design that fosters player connection with their pet and to detail the technical and user experience requirements for achieving this. We plan to do this by define core gameplay mechanics, establishing classes and relationships through UML class diagrams, create a user-centric design especially for young audiences, implement engaging interactions, ensure system responsiveness and feedback, and promote long-term engagement. This design document will serve as the blueprint for the design and development of the virtual pet game, ensuring that each objective contributes to a cohesive, enjoyable user experience.</p><h3 dir="auto">2.3 Project References</h3><p dir="auto">In this project, we will be referring to the project outline provided by Dr. Daniel Servos:</p><p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://westernu.brightspace.com/d2l/lms/dropbox/user/folder_submit_files.d2l?db=46343&amp;grpid=62317&amp;isprv=0&amp;bp=0&amp;ou=28403">https://westernu.brightspace.com/d2l/lms/dropbox/user/folder_submit_files.d2l?db=46343&amp;grpid=62317&amp;isprv=0&amp;bp=0&amp;ou=28403</a></p><h2 dir="auto">3) Class Diagram</h2><h3 dir="auto">3.1 Detailed Project Class Diagram</h3><h3 dir="auto">3.2 Diagram Description</h3><h2 dir="auto">4) User Interface Mockup</h2><h3 dir="auto">4.1 Interactive Interface Mockup/Wireframe</h3><p dir="auto">The source file for this wireframe</p><p dir="auto">Main Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/4ecc29b9f4c89f80562e2bd2c5d1f004/image.png" alt="image.png"></p><p dir="auto">Start New Game</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/38b8ec3fd305cb3aefded4c594d13591/image.png" alt="image.png"></p><p dir="auto">Game Main Screen</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/fbe482e6b359c5c7bbd048a6a2900883/image.png" alt="image.png">Player Inventory Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/efd1675aa782d86c8ba985751c89d362/image.png" alt="image.png"></p><p dir="auto">Save Game Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/541a14b911308b540fdbd6d18b70104e/image.png" alt="image.png"></p><p dir="auto">Load Game Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/325d3e16e7d16fdd2d20e68e9ef1a024/image.png" alt="image.png"></p><p dir="auto">Instructions Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/e15b973e3fdb7cc720a08ab063492898/image.png" alt="image.png"></p><p dir="auto">Parental Control Login</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/5eb8b720ede1fbd41ad514d9ee637a39/image.png" alt="image.png"></p><p dir="auto">Parental Controls Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/ba5aace094602d63026027b8436d8e2a/image.png" alt="image.png"></p><p dir="auto">Child's Playtime Statistics Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/65bc38db289d30f6665274b9f63bf540/image.png" alt="image.png"></p><p dir="auto">Parental Changes Menu</p><p dir="auto"><img src="/courses/2024/09/COMPSCI2212/group34/-/wikis/uploads/6b5f18e989a9fe946ee06ed8cb188970/image.png" alt="image.png"></p><h3 dir="auto">4.2 Wireframe Descriptions</h3><p dir="auto">When the <strong>Start New Game</strong> option is selected, the player will be shown images of the three possible pets to choose from. Once a pet is selected, the game transitions to the main game screen. The <strong>Game Screen</strong> is where the player interacts most frequently, monitoring their pet's stats like sleep, fullness, happiness, and health. The player can use three action buttons to improve their pet's condition. They can also navigate back to the main menu, save their game, or open the inventory from here.</p><p dir="auto">The <strong>Player Inventory Menu</strong> displays the player's collected items, such as gifts or food for their pet. The player can use these items or exit the inventory to return to the game screen. When saving the game, the <strong>Save Game Menu</strong> allows the player to choose one of three save slots to store their progress, including the pet's vitals, score, and inventory. Saved games can be loaded from the <strong>Load Game Menu</strong>, which also provides error messages if an empty save slot is selected.</p><p dir="auto">The <strong>Instructions Menu</strong> contains an instructional video to guide the player through the game. For parental oversight, the <strong>Parental Control Login</strong> requires a password to access the <strong>Parental Controls Menu</strong>, where parents can view their child’s playtime statistics or make adjustments to the game. The <strong>Child's Playtime Statistics Menu</strong> shows total and average playtime, with an option to reset these stats. Finally, the <strong>Parental Changes Menu</strong> lets parents set playtime restrictions and even revive a pet if needed.</p><h2 dir="auto">5) File Formats</h2><p dir="auto">For this project, CSV will be used to store essential game data, including virtual pet stats, inventory items, and the pet’s current state. Since there is only one player, all player data will be consistent across the three possible save files. CSV is chosen for its simplicity and ease of use, allowing the game’s state to be stored and retrieved efficiently. Each save file organizes the data into rows and columns, separated by commas, ensuring an accessible structure for managing game state information.</p><p dir="auto">The save files will be named save1.csv, save2.csv, and save3.csv. Each will contain the following columns in this order:</p><p dir="auto">1. Coins: the amount of in-game currency the player has.</p><p dir="auto">2. Total_Playtime : the total time the player has spent in the game.</p><p dir="auto">3. "Average_Playtime_Per_Session" : the average duration of each game session.</p><p dir="auto">4. "Pet_State" : the current state of the pet (e.g., Dead, Sleeping, Angry, Hungry, Normal).</p><p dir="auto">For virtual pet data, the save files will store:</p><p dir="auto">1. "Pet_Name": the name of the virtual pet.</p><p dir="auto">2. "Fullness_Level": the pet’s fullness score.</p><p dir="auto">3. "Happiness_Level": the pet’s happiness score.</p><p dir="auto">4. "Health_Status": the overall health of the pet.</p><p dir="auto">5. "Sleep_Level": the pet’s sleep status.</p><p dir="auto">6. "Is_Alive”: a boolean value to track if the pet is alive.</p><p dir="auto">7. "Last_Interaction": the date and time of the last interaction with the pet.</p><p dir="auto">The player’s inventory will also be stored in the save files:</p><p dir="auto">1. "Food_Items": the quantity and type of food items available.</p><p dir="auto">2. "Gifts": the quantity and type of gifts in the player’s inventory.</p><p dir="auto">The "Pet_State" will determine which commands are available to the player. In the **Dead State**, no commands will be available as the pet is no longer alive. In the **Sleeping State**, the player will also be unable to issue commands until the pet wakes up. In the **Angry State**, only the "Give Gift" and "Play" commands will be available to help calm the pet. In the **Hungry State**, all commands will be available to address the pet’s needs, while in the **Normal State**, all commands will be available as the pet is in a balanced condition.</p><p dir="auto">In addition, parents will have the ability to set time-of-day limits for when the entire game can be played. This parental control feature will help regulate the child's game access based on specific times of the day. The OpenCSV library will handle reading from and writing to these CSV files, making saving and loading seamless. This system ensures that game data is well-organized, accessible, and easy to manage while tracking the player’s progress, virtual pet stats, inventory, and pet states.</p><h2 dir="auto">6) Development Environment</h2><h2 dir="auto">7) Patterns</h2><p dir="auto">These are the patterns that will be used in our virtual pet game, named Petopia:&nbsp;</p><p dir="auto"><strong>Model-View-Controller (MVC) - Architectural Pattern</strong></p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">What is the pattern? The MCV pattern is an architectural pattern that separates an application into three main components:&nbsp;</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Model (data)&nbsp;</p></li><li dir="auto"><p dir="auto">View (UI)</p></li><li dir="auto"><p dir="auto">Controller (logic)&nbsp;</p></li></ul></li><li dir="auto"><p dir="auto">What is the reference? MVC Pattern - Microsoft Docs&nbsp;</p></li><li dir="auto"><p dir="auto">Why is the pattern appropriate for the project? This pattern is ideal for organizing code in a way that clearly separates the user interface from business logic and data handling. The separation allows developers to work independently on the UI and logic components, making it easier to manage the project and extend game functionality.&nbsp;</p></li><li dir="auto"><p dir="auto">How will we applying the pattern? In Petopia:</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">the model will represent the pet’s health, happiness, fullness, and sleep attributes.&nbsp;</p></li><li dir="auto"><p dir="auto">The view will handles how these attributes are displayed to the player, updating the pet’s state changes.&nbsp;</p></li><li dir="auto"><p dir="auto">The controller handles interactions, updating the model based on the players decisions and interactions, updating the model based on the player.&nbsp;</p></li></ul></li></ul><p dir="auto"><strong>Observer Pattern - Object-Oriented Pattern</strong>&nbsp;</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Defines a one-to-many relationship between objects so that when the subject changes state, all the observer objects are notified and updated automatically.&nbsp;</p></li><li dir="auto"><p dir="auto">Reference: Observer Pattern - Refactoring Guru&nbsp;</p></li><li dir="auto"><p dir="auto">Several components may need to automatically update when the pet’s attributes change. This pattern will allow these components to stay synchronized without tightly coupling different parts of the code. When it comes to software development we want low coupling, high cohesion!&nbsp;</p></li><li dir="auto"><p dir="auto">Health, happiness, sleep, and fullness can be set as a subject and any UI components or notifications that display these states can act as observers. When an attribute is updated observers will automatically adjust to reflect the new state, keeping the player informed of the status at all times.&nbsp;</p></li></ul><p dir="auto"><strong>Command Pattern - Object Oriented Pattern</strong>&nbsp;</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Description: the command pattern encapsulates a request as an object allowing for paramterization of clients with queues, requests, and operations.&nbsp;</p></li><li dir="auto"><p dir="auto">Command Pattern - Refactoring Guru&nbsp;</p></li><li dir="auto"><p dir="auto">This pattern allow for a flexible approach to handling player action. Thus, it will be easy to handle feeding, playing with, giving, or putting the pet to sleep. It enables easy addition, undoing or queuing of commands without modifying the core classes.&nbsp;</p></li><li dir="auto"><p dir="auto">Each action can be represented as a command object, encapsulating the action and its parameters. This allows the game to queue up actions or even implement an “undo” feature if desired, enhancing the users experience with the game.&nbsp;</p></li></ul><p dir="auto"><strong>Card Sorting - UX/UI Pattern</strong>&nbsp;</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Card sorting is a UX/UI technique used to organize information intuitively by categorizing related items.&nbsp;</p></li><li dir="auto"><p dir="auto">Card Sorting - Nielsen Norman Group&nbsp;</p></li><li dir="auto"><p dir="auto">Organizing the game’s menu options and attributes clearly in crucial for an intuitive player experience, especially for younger or casual users.&nbsp;</p></li><li dir="auto"><p dir="auto">Use card sorting to test menu structures or interface layouts, ensuring the actions are grouped in a way that aligns with player expectations. This will help create a more seamless and engaging interaction flow.&nbsp;</p></li></ul><p dir="auto"><strong>Progressive Disclosure - UX/UI Pattern</strong></p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">A technique for reducing information overload by only showing essential information at first and revealing additional details or options as needed.&nbsp;</p></li><li dir="auto"><p dir="auto">Progressive Disclosure - Interaction Design Foundation&nbsp;</p></li><li dir="auto"><p dir="auto">This technique avoids overwhelming players, especially first-time users, the game can reveal only essential details at first and provide acces to additional details once they become relevant.&nbsp;</p></li><li dir="auto"><p dir="auto">Initially, the main attributes may be displayed prominently while less crucial information is hidden in secondary screens. This helps maintain a clean UI while keeping the player focused on core interactions.&nbsp;</p></li></ul><h2 dir="auto">8) Additional Diagrams (Optional)</h2><h2 dir="auto">9) Design Documentation Summary</h2><!--EndFragment-->
</body>
</html># Project Title: Petopia

[[_TOC_]]

## 1) Main Page

**_This is the design documentation for project Petopia._**

### Revision History

| Version | Date | Author(s) | Summary of Changes |
|---------|------|-----------|--------------------|
| 1 | Oct 20th | Ade | Setting the layout for the Design Documentation |
| 2 | Nov 6th | Isabella | Wrote the overview, objectives, and references |
| 3 | Nov 7th | Isabella | Added the patterns |
| 4 | Nov 9th | Thevindu | Balsamic Wireframes with descriptions added |
| 5 | Nov 10th | Thevindu | File Formats added |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

## 2) Introduction

### 2.1 Project Overview

This virtual pet game, named Petopia, is a fun way for players to experience the responsibilities of pet care in a digital fashion. The goal of this game is keep four core aspects of pet well-being in-tact: health, happiness, fullness, and sleep. Players are encouraged to maintain their pet-s well-being by engaging with the pet, ensuring its well taken care of, and monitoring it status. By balancing these elements, the game promotes ongoing engagement and offers players a regarding experience of nurturing and companionship.

As a team, we will develop this exciting game by including features that allow players to monitor and interact with their pet through a user-friendly and user-centric interface. Key design requirements include intuitive UI to track the pet's needs, visually appealing animations to enhance the pet's personality, immersive sound effects, and responsive feedback to allow the players to understand the effects of their actions towards the pet. This approach aims to create an interactive, delightful experience where players feel a sense of connection with their virtual pet, just as if it is real life!

### 2.2 Project Objectives

The primary objectives of this design document and the virtual pet game project are to outline a clear, engaging design that fosters player connection with their pet and to detail the technical and user experience requirements for achieving this. We plan to do this by define core gameplay mechanics, establishing classes and relationships through UML class diagrams, create a user-centric design especially for young audiences, implement engaging interactions, ensure system responsiveness and feedback, and promote long-term engagement. This design document will serve as the blueprint for the design and development of the virtual pet game, ensuring that each objective contributes to a cohesive, enjoyable user experience.

### 2.3 Project References

In this project, we will be referring to the project outline provided by Dr. Daniel Servos:

https://westernu.brightspace.com/d2l/lms/dropbox/user/folder_submit_files.d2l?db=46343&grpid=62317&isprv=0&bp=0&ou=28403

## 3) Class Diagram

### 3.1 Detailed Project Class Diagram

### 3.2 Diagram Description

## 4) User Interface Mockup

### 4.1 Interactive Interface Mockup/Wireframe

The source file for this wireframe

Main Menu

![image.png](uploads/4ecc29b9f4c89f80562e2bd2c5d1f004/image.png)

Start New Game

![image.png](uploads/38b8ec3fd305cb3aefded4c594d13591/image.png)

Game Main Screen

![image.png](uploads/fbe482e6b359c5c7bbd048a6a2900883/image.png)Player Inventory Menu

![image.png](uploads/efd1675aa782d86c8ba985751c89d362/image.png)

Save Game Menu

![image.png](uploads/541a14b911308b540fdbd6d18b70104e/image.png)

Load Game Menu

![image.png](uploads/325d3e16e7d16fdd2d20e68e9ef1a024/image.png)

Instructions Menu

![image.png](uploads/e15b973e3fdb7cc720a08ab063492898/image.png)

Parental Control Login

![image.png](uploads/5eb8b720ede1fbd41ad514d9ee637a39/image.png)

Parental Controls Menu

![image.png](uploads/ba5aace094602d63026027b8436d8e2a/image.png)

Child's Playtime Statistics Menu

![image.png](uploads/65bc38db289d30f6665274b9f63bf540/image.png)

Parental Changes Menu

![image.png](uploads/6b5f18e989a9fe946ee06ed8cb188970/image.png)

### 4.2 Wireframe Descriptions

When the **Start New Game** option is selected, the player will be shown images of the three possible pets to choose from. Once a pet is selected, the game transitions to the main game screen. The **Game Screen** is where the player interacts most frequently, monitoring their pet's stats like sleep, fullness, happiness, and health. The player can use three action buttons to improve their pet's condition. They can also navigate back to the main menu, save their game, or open the inventory from here.

The **Player Inventory Menu** displays the player's collected items, such as gifts or food for their pet. The player can use these items or exit the inventory to return to the game screen. When saving the game, the **Save Game Menu** allows the player to choose one of three save slots to store their progress, including the pet's vitals, score, and inventory. Saved games can be loaded from the **Load Game Menu**, which also provides error messages if an empty save slot is selected.

The **Instructions Menu** contains an instructional video to guide the player through the game. For parental oversight, the **Parental Control Login** requires a password to access the **Parental Controls Menu**, where parents can view their child’s playtime statistics or make adjustments to the game. The **Child's Playtime Statistics Menu** shows total and average playtime, with an option to reset these stats. Finally, the **Parental Changes Menu** lets parents set playtime restrictions and even revive a pet if needed.

## 5) File Formats

For this project, CSV will be used to store essential game data, including virtual pet stats, inventory items, and the pet’s current state. Since there is only one player, all player data will be consistent across the three possible save files. CSV is chosen for its simplicity and ease of use, allowing the game’s state to be stored and retrieved efficiently. Each save file organizes the data into rows and columns, separated by commas, ensuring an accessible structure for managing game state information.

The save files will be named save1.csv, save2.csv, and save3.csv. Each will contain the following columns in this order:

1\. Coins: the amount of in-game currency the player has.

2\. Total_Playtime : the total time the player has spent in the game.

3\. "Average_Playtime_Per_Session" : the average duration of each game session.

4\. "Pet_State" : the current state of the pet (e.g., Dead, Sleeping, Angry, Hungry, Normal).

For virtual pet data, the save files will store:

1\. "Pet_Name": the name of the virtual pet.

2\. "Fullness_Level": the pet’s fullness score.

3\. "Happiness_Level": the pet’s happiness score.

4\. "Health_Status": the overall health of the pet.

5\. "Sleep_Level": the pet’s sleep status.

6\. "Is_Alive”: a boolean value to track if the pet is alive.

7\. "Last_Interaction": the date and time of the last interaction with the pet.

The player’s inventory will also be stored in the save files:

1\. "Food_Items": the quantity and type of food items available.

2\. "Gifts": the quantity and type of gifts in the player’s inventory.

The "Pet_State" will determine which commands are available to the player. In the \*\*Dead State\*\*, no commands will be available as the pet is no longer alive. In the \*\*Sleeping State\*\*, the player will also be unable to issue commands until the pet wakes up. In the \*\*Angry State\*\*, only the "Give Gift" and "Play" commands will be available to help calm the pet. In the \*\*Hungry State\*\*, all commands will be available to address the pet’s needs, while in the \*\*Normal State\*\*, all commands will be available as the pet is in a balanced condition.

In addition, parents will have the ability to set time-of-day limits for when the entire game can be played. This parental control feature will help regulate the child's game access based on specific times of the day. The OpenCSV library will handle reading from and writing to these CSV files, making saving and loading seamless. This system ensures that game data is well-organized, accessible, and easy to manage while tracking the player’s progress, virtual pet stats, inventory, and pet states.

## 6) Development Environment

## 7) Patterns

These are the patterns that will be used in our virtual pet game, named Petopia: 

**Model-View-Controller (MVC) - Architectural Pattern**

* What is the pattern? The MCV pattern is an architectural pattern that separates an application into three main components: 
  * Model (data) 
  * View (UI)
  * Controller (logic) 
* What is the reference? MVC Pattern - Microsoft Docs 
* Why is the pattern appropriate for the project? This pattern is ideal for organizing code in a way that clearly separates the user interface from business logic and data handling. The separation allows developers to work independently on the UI and logic components, making it easier to manage the project and extend game functionality. 
* How will we applying the pattern? In Petopia:
  * the model will represent the pet’s health, happiness, fullness, and sleep attributes. 
  * The view will handles how these attributes are displayed to the player, updating the pet’s state changes. 
  * The controller handles interactions, updating the model based on the players decisions and interactions, updating the model based on the player. 

**Observer Pattern - Object-Oriented Pattern** 

* Defines a one-to-many relationship between objects so that when the subject changes state, all the observer objects are notified and updated automatically. 
* Reference: Observer Pattern - Refactoring Guru 
* Several components may need to automatically update when the pet’s attributes change. This pattern will allow these components to stay synchronized without tightly coupling different parts of the code. When it comes to software development we want low coupling, high cohesion! 
* Health, happiness, sleep, and fullness can be set as a subject and any UI components or notifications that display these states can act as observers. When an attribute is updated observers will automatically adjust to reflect the new state, keeping the player informed of the status at all times. 

**Command Pattern - Object Oriented Pattern** 

* Description: the command pattern encapsulates a request as an object allowing for paramterization of clients with queues, requests, and operations. 
* Command Pattern - Refactoring Guru 
* This pattern allow for a flexible approach to handling player action. Thus, it will be easy to handle feeding, playing with, giving, or putting the pet to sleep. It enables easy addition, undoing or queuing of commands without modifying the core classes. 
* Each action can be represented as a command object, encapsulating the action and its parameters. This allows the game to queue up actions or even implement an “undo” feature if desired, enhancing the users experience with the game. 

**Card Sorting - UX/UI Pattern** 

* Card sorting is a UX/UI technique used to organize information intuitively by categorizing related items. 
* Card Sorting - Nielsen Norman Group 
* Organizing the game’s menu options and attributes clearly in crucial for an intuitive player experience, especially for younger or casual users. 
* Use card sorting to test menu structures or interface layouts, ensuring the actions are grouped in a way that aligns with player expectations. This will help create a more seamless and engaging interaction flow. 

**Progressive Disclosure - UX/UI Pattern**

* A technique for reducing information overload by only showing essential information at first and revealing additional details or options as needed. 
* Progressive Disclosure - Interaction Design Foundation 
* This technique avoids overwhelming players, especially first-time users, the game can reveal only essential details at first and provide acces to additional details once they become relevant. 
* Initially, the main attributes may be displayed prominently while less crucial information is hidden in secondary screens. This helps maintain a clean UI while keeping the player focused on core interactions. 

## 8) Additional Diagrams (Optional)

## 9) Design Documentation Summary