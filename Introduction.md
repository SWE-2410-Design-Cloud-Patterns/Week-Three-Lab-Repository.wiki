
## Introduction
A common travel game is to find the letters in a word on the license plates of vehicles that you see on the road. For example, 
the license plates ATT-351 and CPO-OO3 would be sufficient to match “CAT”. 

For this lab, you will be given code that draws cars, buses, and a person moving around a map. As the person comes into contact with a car, 
that car’s plate will be used to match letters  in various keywords. The first keyword you will match is “MSOE”. Your implementation 
will use the Observer Pattern.

### The ```CityMap```
The key class in this is ```CityMap```. It displays a portion of Milwaukee. This map is just for reference - your game pieces will not 
actually  follow the roads and will even float across the harbor. This map also includes a ```Museum``` represented by a rectangular area you 
can walk through. The moving objects are subclasses of the abstract class MobileEntity. We use the term “tagging” to mean colliding with 
another object. The base class ```Taggable``` are those objects that can collide with other objects.

### The Given Code
The code is given to draw the actors on the map. It is essential to implement a simple game based on a tourist visiting the city and
completing challenges. For this part, the following challenge must be done:
 - Enter the Art Museum

## The Challenge
In this challenge, the game displays a picture of The Wood Gatherer whenever the person enters the rectangle representing the location 
of the Milwaukee Art Museum (MAM). This picture is shown in the status area on the right hand side of the screen.

When the program starts up, it will display just the message Challenge: Find art in the status area. Once the user enters the museum, 
it will display the woodcutter image. The woodcutter image is available in the repository folder src/mketour/img. You can model the 
code for loading it after the code that loads the images for the cars, buses, and person.