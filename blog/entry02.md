# Entry 2
##### Dec/20/26

### Context & Conent
Since the last FP blog, I've began coding my FP, learning code, and working on making my game. I currently have the basics complete setup of the game and in the blog ill talk about the main code that i've made to the game. Like the creation of my sprites, adding sound, and adding a moving screen.

### Implication
With the creation of my runner game, (no internet dinosaur game esque) I looked at their example code of how to create a runner, wrote my first sprite, and to make the screen move. For example:

``` js
    //Code used to load the sprite. Writing its name first, then where it's locaiton in the file is.
    loadSprite("papa", "Sprites/papa.png")


    // Add player inside the scene (Had it renamed to "player" so all functions for the playable cahracter sprite match. Every other sprite just had its name)
    const player = add([
        sprite("papa"),
        pos(80, 40),
        area(),
        body(),
    ])

 // Code to crea floor
    add([
        rect(width(), FLOOR_HEIGHT),
        outline(4),
        pos(0, height()),
        anchor("botleft"),
        area(),
        body({ isStatic: true }),
        color(0, 0, 0),
    ])

    // Code to make the sprite jump
    function jump() {
        if (player.isGrounded()) {
            player.jump(JUMP_FORCE)
        }
    }

    onKeyPress("space", jump)
    onClick(jump)
```
With this code, I learnt that `pos()` is for where on the screen you want your sprite to be, `area()` to determine whether an object collides. (In the game, hitting a wall, or a specific enemy will resort in the game restarting) `anchor("botleft")` was used to hold specific objects, and in this case, non stop moving left. Finally, something important when loading any sort of sprite, within their `add ([###])` code bracket, `sprite()` is very important, as naming the sprite allows kaboom to know which sprite is being used, what qualities are in it, and also is what makes it run. However, you could also switch the sprite for a shape, like a rectangle, polygon, or a circle, but that's for placeholders, or if you're looking for simple shapes for your game.

Another thing learnt was loading music/sound and loading enemies and other sprites. Having two folders, one for sprites, and one for sounds, I add any, specifically, `.mp3` files, and put them in `loadSound("name","name.mp3")` and apply them to a sprite, for example:
``` js
    // I have these two loads. One for the sprite, and one for the sound.
    loadSprite("bumpy", "Sprites/bumpy.png")
    loadSound("pumpHit", "Sound/pump.mp3")

    // In this case, I have the sound played AFTER the sprite is collided with, which, when hit, plays the sound that I loaded.
    player.onCollide("enemy", (enemy) => {
            destroy(enemy)
            play("pumpHit")
        })
```

See how `loadSprite("X")` is there for my sprite, that is to have its code available for summon. To actually set it in game, I'd need to write some code, which I did, and altered to my liking to appear on my game just how I liekd it:
``` js
// adds my random sprite
    function spawnBumpy()
    {
        add([
        sprite("bumpy"),
        pos(width(), rand(300, height() - FLOOR_HEIGHT - 50)),
        anchor("botleft"),
        scale(2),
        area(),
        move(LEFT, SPEED),
        offscreen({ destroy: true }),
        "enemy",
        ])
        wait(rand(1, 3), spawnBumpy)
    }

    spawnBumpy()

    player.onCollide("enemy", (enemy) => {
        destroy(enemy)
        play("pumpHit")
    })
```

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)