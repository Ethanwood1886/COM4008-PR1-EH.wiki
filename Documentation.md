**Inspiration**
The inspiration for our game came from Pygame in 90 Minutes - For Beginners by Tech with Tim.


**Design considerations**
 (What preparation was made before coding? Which classes were identified any why? Provide an overview of the classes in your project and what the key attributes and behaviours are.)

* Watched tech with Tim video to understand code 
* Before deciding on our game, we wanted to find inspiration for what we'd create. We came across a 90 minute tutorial on youtube, posted by Tech with Tim, which helped us understand the necessary code to create our game.
* decided on game theme, characters and sounds 
* thought how we can improve the game/ make it our own
       - add extra effects e.g. power ups that give you extra life, walls built on screen to help defend player
After deciding on the basis of our game, we chose to include extra effects that made the game more personal to our needs. We did this by adding power ups- which gave characters extra lives and by adding blocks around the map, which would crumble when hit. 

* WRITE ABOUT CLASSES


**Development of the game**
 (Did you encounter any issues and how were the overcome?) 

* We struggled to upload our image as a png, without the background. We tried different methods of coding to get rid of the background, but nothing worked. When we returned to our original code, it started working exactly like we wanted- we still don't know how we made it work. 
* After creating middle border on the screen, the right player was able to cross over to the other side of the screen. This is because we forgot to change the boundaries for this image since it's different to the left image. 
* We had an issue where the bullets weren't showing on our screen, but they were taking away a life immediately after being shot. After looking further into the code, we noticed it was because we had set the player's size as the same height and width as the screen. To resolve this issue, we assigned the players height and width to a different variable name so that the programme didn't mix it with the screen's size.
* our bullet sound goes off every time we move the mouse on the screen 


**Evaluation and reflection**
 (What lessons did you learn? What would you improve next time?)

* After creating our first code, I learnt that its harder for the computer to retrieve the files which are in folders that are in other folders. I came across multiple instances where my programme got confused and couldnt retrieve the files. In our new game, we ensured that we downloaded everything in a simpler place within our gdrive so the computer could easily get the files 
* We realised that saving files with spaces in them also affected how it read the file location, therefore we took out spaces/ addes _ in between words instead. 
* Improving the layout of the code, all fixed variables are included in one area, like the top of the screen. 
* After creating the borders on either side of the screen for our soldiers, we realised that he didnt go to the edge of the screen. Next time we could slightly change the code so that it considers the blank area of the soldiers image.