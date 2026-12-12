# Tool Learning Log

## Tool: **GDevelop & Kaboom**

## Project: **Freedom Project (game)**

---

### Oct/25/26:
* Today I looked at Kaboom.js and started reading some of the codes, and their descriptions are kind of vague. And my research further into GDevelop have seen to be unsucessful since, I can see how to make a game, but cannot seem to figure out how to use JS to optimize a game.

### Oct/19/26:
* Today I began to look in GDevelop to see how it works. It seems very interesting and fun, but at my current stance, I'm trying to connect it to JS or have it run both as the site and a mix of JS for code.

### Nov/4/26:
* After viewing code of a Gdevelop endless runner game as concept, the setup of how it runs seens to be a lot of conditions, and return functions, but written not in code, but something like code.org and scratch sort of layout, I didn't edit any code, but looking at the code, it doesn't seem hard, I just need to add elements and sprites, and optionally, give them function.


### Nov/23/26:
* Starting the 16, I had switched my code of choice to kaboom.js since it seemed easier to look into, and upon looking at the code, It seems simple to impliment multiple aspects of kaboom into my game, like sprites, runner type games, potential obstacles, and lastly, effects as a result of something, that I could use to make my game more interactive, or interesting.

### Nov/27/26
* I finally began making my code, and was able to import my own png sprite, in my runner, altered the colors, and got the code to function without breaking. Learning how the LoadSprite() code works, creating, `loadSprite("papa", "Sprites/papa.png")`. Next, ill learn how to make the sprite animated. If not, ill try to add coins, or like abilities and such.

### Nov/28/26:
* After setting up my new sprite, I added a new sprite, and added sound to it upon touch. Like, `player.onCollide("enemy", (enemy) => {destroy(enemy)play("pumpHit")})` & `loadSound("pumpHit", "Sound/pump.mp3")` which loads a sound to my entity.

### Dec/12/26
* Today, while working on my tool, I learnt three things: 1) `Scale()` , 2) `ofscreen( { destroy: } )` , and 3) `move(dir,#)` . I found that scale allows me to, as the name implies, scale my sprites. Either smaller or bigger, all to my depended liking. ofscreen was useful to know for whenever something passes the screen, it'll just destroy itself, which may be useful to reduce lag. I know how move works, but now adding a number to the second part as I did onto the game, it now moves on its own against the speed of the game, or faster, as I used on my newest sprite of Mr Mueller.

### / /


<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
