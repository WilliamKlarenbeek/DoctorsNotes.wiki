# Map System
The Map system for Doctor’s Notes was designed in unity by Shiva Gupta. The main purpose of the map is to provide a navigation space for the whole game. The different buttons represent the different towns/locations that can be visited by the player. Random events will also be added to the map eventually. The different buttons are essentially just different scenes that can be both locked/unlocked based on the game developer. If a scene is unlocked and if it is clicked on by the player then the scene loads using the scene manager’s default functionality in Unity. Button name is passed in as a string which is then used to load the level/location. 
![Map_Prototype_1](https://github.com/WilliamKlarenbeek/DoctorsNotes/blob/dev-time-tracking/Map_prototype_1.PNG)

# Linear Timer 
It was conceptualized that a visual timer in the map section would add to the intended emotion. So a system was developed by Shiva Gupta. It was achieved using the fill image functionality in Unity where we can assign an image, in our case a solid color, to a UI panel and then use the fill amount attribute to manipulate the image. This gives a clean look to the timer while basing it on a simple float value to depict the amount to be filled. This value can further be manipulated in code based on usage. For now, the timer is just used to depict in game-time whose upper limit is customizable and it resets once it fills up to 100 percent. 
![Map_prototype_Timer](https://github.com/WilliamKlarenbeek/DoctorsNotes/blob/dev-time-tracking/Map_prototype_timer.PNG)

***
[[The Machinery|The Machinery]] | [[Home|home]]