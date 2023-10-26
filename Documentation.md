**Inspiration**
The inspiration for our game came from Pygame in 90 Minutes - For Beginners by Tech with Tim.

**Design considerations**
 (What preparation was made before coding? Which classes were identified any why? Provide an overview of the classes in your project and what the key attributes and behaviours are.)

* Watched tech with Tim video to understand code 
* decided on game theme, characters and sounds 
* thought how we can improve the game/ make it our own
       - add extra effects e.g. power ups that give you extra life, walls built on screen to help defend player

* WRITE ABOUT CLASSES


**Development of the game**
 (Did you encounter any issues and how were the overcome?) 

* our picture file, which we thought was a png, only uploaded with the full background

* After creating middle border on the screen, the left player still crossed over a little. The code only looks at the image from its (0,0)- the furthest left point. Therefore, images width was able to cross over. We then had to consider the images width into our equation, so
yellow.x + VEL + yellow.width < BORDER.x
This meant that our new code states objects width wont cross either. 

* our bullet sound goes off every time we move the mouse on the screen 


**Evaluation and reflection**
 (What lessons did you learn? What would you improve next time?)

* After creating our first code, I learnt that its harder for the computer to retrieve the files which are in folders that are in other folders. I came across multiple instances where my programme got confused and couldnt retrieve the files. In our new game, we ensured that we downloaded everything in a simpler place within our gdrive so the computer could easily get the files 
* We realised that saving files with spaces in them also affected how it read the file location, therefore we took out spaces/ addes _ in between words instead. 
* Improving the layout of the code, all fixed variables are included in one area, like the top of the screen. 