## Mixing.  
Mixing or treatment is the process wherein the player combines Inventory Resources (represented as herbs and similar reagents) to create potions and medicines for treating NPC patients.  
In a mixing scenario the player is presented with UI and art representing a room with an ill patient. The player engages in an "examination" mini-game to identify the problems that need solving. Once the problems are identified the player uses their stock of reagents to create the appropriate medicines for each problem.

### The Colour Variable
Medicines and Reagents retain properties that are represented by colour values/ variables. Reagents relating to skin-based illnesses primarily have **red** colour values, reagents used for mixtures relating to blood have **green** and other internally medicinal reagents have **blue**. Illness-problems are also represented by combination colours and are therefore solved by combining the correct reagents to produce their colour. e.g. A problem in the lungs might be purple therefore requiring some reagents that have red and blue values.
Specific reagents are listed in the [[Narrative|Narrative]] section of the wiki.
![Potions of the colours red, blue, and green, with potions featuring their combined colours below](https://i.postimg.cc/T1DDmPKk/Potions.png) <br>
<sub>Red, blue, yellow, purple, yellow, and teal potions on a table with a cauldron, mortar and pestle, and an empty beaker.</sub>

### Black Variable
Some reagents have another variable called 'Black'. The reagent's own Black value is then added into the potion's Black value, when it is used as an ingredient for mixing. The Black value can also increase/ be created if a mixing process goes wrong _(i.e: The player lets the reagent boil in the cauldron for too long)_.
This also determines the colour of the potion; how dark the potion will be. If the too much Black builds up in the patient, the patient dies.
![A black potion](https://i.postimg.cc/1tTFfF3n/Potion-Black.png) <br>
<sub>A completely black potion on a table with a cauldron, and mortar and pestle.</sub>

## Inventory Resources.  
Inventory resources account for the player's selection of components for mixing/treatment of patient-NPCs. These resources are acquired from **shopping** events, some random travel events, and the player-action of sending the apprentice-NPC on a gathering expedition.

Visually this will be represented in a tome, which can be moved on and off screen via the click of a button on the top left corner of the screen (the button itself also visually represents the tome). 
The tome - when revealed, lists the name, image and quantity of the currently selected reagent and tool. The player can then choose which item they want to view/ select by toggling the 'left' and 'right' buttons to switch between different pages. Different categorical buttons also exist within the tome, which will direct the player between the different types of items the player can select from - since tools and reagents are segregated.
![An example of the tome and its contents]([![Doctor-s-Notes-Tome-Example.png](https://i.postimg.cc/Vkvz7sMf/Doctor-s-Notes-Tome-Example.png)](https://postimg.cc/ts00Jj2w))
The tome also functions as the location from which the player will drag and drop these items in the mixing process via dragging the image of the item onto the table, thereby creating an interactive version of the item, and reducing its quantity by one (the player cannot instantiate an item if its current quantity is zero). Said item can also be dragged off the table to add it back into the tome.

## Shopping.  
Shopping events are one of the main process for acquiring Inventory Resources.  
Treatment of patient-NPCs and some random travel events reward the player with a currency resource. This currency can then be exchanged with merchant NPCs that may approach the Doctor-PC during town events, in exchange for various types of reagents.
![An example of the shop UI]([![Doctor-s-Notes-Shop-Example.png](https://i.postimg.cc/7bvSKttD/Doctor-s-Notes-Shop-Example.png)](https://postimg.cc/YL349Rwy))
***
# To-Do List:  
* Diagram(s) of mixing process.
***
[[The Machinery|The Machinery]] | [[Home|home]]