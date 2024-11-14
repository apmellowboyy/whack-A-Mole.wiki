# Pygame Introduction

![80135573](https://github.com/user-attachments/assets/1e0162f8-5619-4851-8bad-54f7b79e93ea)

Pygame is a game development api for Python created in 2000 by developer Pete Shinner. Pygame is built from the 'Simple DirectMedia Layer (SDL)' which is a library with audio and graphical capabilities. The api has a cult like following, with many games posted by developers on their website. 

Ways to play Pygames -
* 1.) Download source code and run in an IDE
* 2 a.) Input "python -m pip install (gameTitle)" to download. (*NO PARENTHESIS*)
* 2 b.) Input "python -m (gameTitle) to run. (*AGAIN NO PARENTHESIS*)


Pygame Catalogue - https://www.pygame.org/tags/all



![imageedit_14_4386175832](https://github.com/user-attachments/assets/6e94919e-046b-410e-84b4-ddb2f19a01d2)
![imageedit_10_9640102503](https://github.com/user-attachments/assets/bc1a45f8-f156-40fd-a424-c27650c4e157)


# PyZero Introduction

![pygamezero1](https://github.com/user-attachments/assets/1d757ce2-b3da-47d6-995d-b9724a32c8b8)

PyZero is a simplified version of the Pygame development api, created in 2014 by developer Daniel Pope. Just like Pygame you can create simple yet entertaining games. The api is aimed at being as beginner friendly as possible and labeled a great tool for teachers. Pygame has a lot of boilerplate and there are some things that are confusing. But PyZero is straightforward and easy to understand, letting you create games with less boilerplate. Which is the basic code structure for game elements to occur.  <br/>

Boilerplate code examples:
* pygame.init() - initializes Pygame
* pygame.display.set_mode() - Displays game window
* pygame.time.Clock() - Control game speed


# Pre - Reqs
In order to use PygameZero you need - 


* Visual Studio 2022 or VsCode
* Python installed
* Python extension installed
* Within a command terminal input 'python -m pip install pgzero'
* Optional - For extra measure input 'python -m pip install pygame' (This will install all of pygame, pyZero comes with)

You should now be able to use PygameZero.

# Training Module Overview
This training module is to teach students the simple fundamentals of Pygame Zero with an original version of the popular existing game 'Whack a Mole'. Pygame Zero is a simplified version of the Pygame api, and is well suited for beginners or teachers teaching game design. Since Python is easy to install through VsCode, we will be using that IDE for this lesson. You will need to install this zip file with pre created 'images' and 'sounds' folders, we will be using them for the game. Images includes a grassy background that fills the game window, as well as a cartoon mole the player clicks on. Inside the sounds folder you have the sound the mole makes when clicked, as well as a banger of a background track!


* [pygameZero (4).zip](https://github.com/user-attachments/files/17593661/pygameZero.4.zip)

![image](https://github.com/user-attachments/assets/cd5e6d34-8076-44fb-b2a2-342eb02b555c)
![image](https://github.com/user-attachments/assets/11c15f28-049a-4cfa-9371-65178f972b34)


# Learning Objectives
* How to properly install pygame Zero. (or Pygame)
* How to draw a game window and background.
* How to insert Actors (or images) into the game.
* How to move an Actor to random areas of the game window. 
* Guided to valuable learning resources.

# Let's Go

Extract the installed pygameZero folder and create a .py file inside. Do not put the file in 'images' or 'sounds'.


![Screenshot 2024-11-04 094215](https://github.com/user-attachments/assets/be739fdd-3e27-4e41-ad0a-cbfc165390ef)


# Important imports

With pgzero installed you must now import it into your code, as well as some built in imports for the game.

```python
import pgzrun
import random
import sys

```
* pgzrun - Pygame zero api.
* random - Built into Python, will be used for the moles location.
* sys - Built into Python, will be used to close game upon time limit.


# Variables 
We're going to need to give the game values, or the variables.
```python
WIDTH = 800
HEIGHT = 600
moleSpawn = 55
timer = 30
score = 0
frame_count = 0
```
* WIDTH and HEIGHT gives the game its window.
* moleSpawn is the speed the mole changes position in the window.
* Timer counts down from 30 seconds.
* Score tracks your clicks from 0.
* frame_count will allow the mole to respawn 

# Music

Add this for the background music to play

```python
sounds.music.play()
```

# Actors

Now we need a mole to click and a background the suites the occasion. 

```python
grass = Actor('grass.png')
mole = Actor('mole.png')
mole.visible = False
```
Actors are entities in your game, and works best with pngs. We have grass being the background and the mole being a cartoon mole. These images were resized using online tools, recommended for ease.

mole.visible allows the mole to appear and respawn throughout gameplay.

# Draw

Now we need to make everything appear using the draw function.

```python
def draw():
    screen.fill((255, 255, 255)) 

    grass.draw() 
    mole.draw()
    
    screen.draw.text(f"Score: {score}", (10, 10), color="black")
    screen.draw.text(f"WHACK-A-MOLE!", (320, 10), color="black")
    screen.draw.text(f"Time: {timer}", (700, 10), color="black") 
```
* Screen draws white, but is covered by grass.draw() and its image.
* mole.draw() displays the cartoon mole.
* screen.draw.text displays various texts on screen for a HUD (Heads up display)

# Update
'def update' is required for all pyZero games to work properly. It updates the game and can handle score, lives, basically anything that can be updated. Since this snippets slightly longer we will explain in comments.

```python
def update():
    #GLOBAL BRINGS IN THE FRAME RATE AND THE TIMER VARIABLES FROM OUTSIDE THE FUNCTION
    global frame_count, timer


  #ADDS 1 EVERY FRAME
    frame_count += 1
#IF THE FRAME COUNT HITS 60 (usually one second) THE TIMER DECREASES BY ONE
#THIS HAPPENS EVERY SECOND TILL THE GAMES OVER
    if frame_count % 60 == 0:  
        if timer > 0:
            timer -= 1

    #THIS DETERMINES WHERE THE MOLE WILL SPAWN USING RANDOM WITH 'mole.x' AND 'mole.y'
    if frame_count % moleSpawn == 0:
        #if not mole.visible:
            mole.x = random.randint(50, WIDTH - 50)
            mole.y = random.randint(50, HEIGHT - 50)
            mole.visible = True
        #else:
         #   mole.visible = False
#IF THE TIMER HITS 0 IT USES THE END GAME FUNCTION WE'LL TALK ABOUT NEXT STEP
    if timer == 0:
        end_game()
```

# Mouse Down
Now let’s add a point to our score when we click on the mole!
First, call the built-in on_mouse_down() function with a pos parameter. Pos is the position we clicked, and Pygame Zero knows its value. Then, we specify that the score variable is global. Inside the if statement, we compare the position we clicked and the current position of our mole. If they match, we add one point to our score, and make our mole invisible.

```python
def on_mouse_down(pos):
    global score
    if mole.collidepoint(pos):
        score += 1
        mole.visible = False
        sounds.eep.play()
```

# End the game
Now we need to end the game when time’s up.
First, we display the text that includes the player’s score. Then we call the built-in sys.exit() function to end the game.

```python
def end_game():
    print("_____________________________")
    print("")
    print(f"You got a score of {score}!")
    print("")
    print("_____________________________")
    sys.exit()
```

# Run the app
Finally, add pgzrun.go() to the end of the code, and save everything. When you click on the triangular Run button, it should open the Pygame Zero Game software window and run your app!

```python
pgzrun.go()
```
![Screenshot 2024-11-05 165251](https://github.com/user-attachments/assets/1857d9d1-a9bf-4723-948b-b39ac6d41647)

# Finale 

With all said and done here is the full code. Have fun whacking moles!
```python
import pgzrun
import random
import sys 
import pygame

# WIDTH, HEIGHT AND SPAWN RATE FOR THE MOLE
WIDTH = 800
HEIGHT = 600
moleSpawn = 55
timer = 45
score = 0
frame_count = 0


sounds.music.play()


grass = Actor('grass.png')
mole = Actor('mole.png')
mole.visible = False


def draw():
    screen.fill((255, 255, 255)) 

    grass.draw() 
    mole.draw()
    
    screen.draw.text(f"Score: {score}", (10, 10), color="black")
    screen.draw.text(f"WHACK-A-MOLE!", (320, 10), color="black")
    screen.draw.text(f"Time: {timer}", (700, 10), color="black") 

def update():
    #GLOBAL BRINGS IN THE FRAME RATE AND THE TIMER VARIABLES FROM OUTSIDE THE FUNCTION
    global frame_count, timer


  #ADDS 1 EVERY FRAME
    frame_count += 1
#IF THE FRAME COUNT HITS 60 (usually one second) THE TIMER DECREASES BY ONE
#THIS HAPPENS EVERY SECOND TILL THE GAMES OVER
    if frame_count % 60 == 0:  
        if timer > 0:
            timer -= 1
    
    
    if frame_count % moleSpawn==0:
        #if not mole.visible:
            mole.x = random.randint(50, WIDTH - 50)
            mole.y = random.randint(50, HEIGHT - 50)
            mole.visible = True
        #else:
         #   mole.visible = False
#IF THE TIMER HITS 0 IT USES THE END GAME FUNCTION WE'LL TALK ABOUT NEXT STEP
    if timer == 0:
        end_game()
#THIS FUNCTION IS CALLED WHEN THE TIMER REACHES 0 
#A COUPLE BASIC PRINTS ARE USED FOR SPACING AS WELL AS DISPLAYING USER SCORE 
#IN THE CONSOLE
def end_game():
    print("_____________________________")
    print("")
    print(f"You got a score of {score}!")
    print("")
    print("_____________________________")
    sys.exit()  
#THIS IS THE MOUSE CLICKS, IF THE MOUSE IS CLICKED WHERE THE
#MOLE IS THE PLAYERS SCORE GOES UP BY 1
def on_mouse_down(pos):
    global score
    if mole.collidepoint(pos):
        score += 1
        
        sounds.eep.play()

pgzrun.go()
```

# Pygame Zero Quiz Assessment
Here's a link to take an assessment:
[https://forms.gle/Gh2RhjEkk83e7zHn8](https://forms.gle/Gh2RhjEkk83e7zHn8)

# Summary

Today we walked through the fundamentals of Pygame Zero, creating a version of whack a mole. With these tools you can create anything your hearts desire. For further education on the topic visit https://pygame-zero.readthedocs.io/en/stable/ for more documentation. Happy coding!
