# About Phaser
We're going to be using the Phaser game engine, found at this github link: https://github.com/photonstorm/phaser/

Additionally, I found several links that helped me learn how to use this engine. Here they are:
Basic platform game: https://phaser.io/tutorials/making-your-first-phaser-3-game/part1
Documentation site: https://newdocs.phaser.io/docs/3.55.2
Code examples for nearly every feature: https://labs.phaser.io/index.html
I was able to learn a lot just by referring to the last two links.

# Basic Game Anatomy

The game happens upon constructing an object called Game.

This Game object holds basic information like the height and width of the screen and the type of physics to use. We're using the Arcade Physics engine for simpler physics.

Eventually it will start a Scene, which is an object containing information for a particular game state.

The Scene is used to hold all the content in the game, such as the level, the character, the controls, and anything else.

Alternatively, you can use a Scene to load important assets or features for use in a later Scene.

The Scene has three main methods that it calls to run the game:
* `preload`: This will "preload" assets by reading different files. These can include images, audio, and .json files. You specify the assets to load in the method body.
* `create`: This method specifies everything the Scene needs to do before starting the game loop in earnest. This usually involves "creating" GameObjects, groups, colliders, and other objects that make up the game.
* `update`: This method runs about once every millisecond. This is where you specify everything that "updates" with time. This includes motion, logic checks, timers, and anything else that should be constantly updated. Many things get updated automatically without having to be specified here, such as an object's position if it has a set velocity or acceleration.
Whenever you're working inside a Scene, you can refer to it and access its inherited functions and variables with the `this` reference. The Scene can do many things automatically for you. If you declare it as `update(time, delta)`, you can use the time variable to update things like counters based on the time passed in milliseconds.

# Important Classes

## Body
This is a physics-based shape. If it's a dynamic body, it can move freely. If it's a static body, it will be immovable, but it can still count towards things like collision checks.

These are usually added as children of other objects like Sprites. They can be operated on independently of their parent objects, but the parent object is usually rendered on top of its body.

You can operate on a body by using functions like `.setVelocity(x, y) or .setBounce(x, y)`. See the documentation for all the things you can do with it: https://newdocs.phaser.io/docs/3.55.2/Phaser.Physics.Arcade.Body

If you want to _get_ information about a body's physics, you will need to write something like `body.position.x` or `body.velocity.x` to get its x-position or x-velocity respectively.

## Sprite
This is an object that is rendered with a particular spritesheet. If 'this' refers to the current scene, the function call `this.physics.add.sprite(x, y, key)` will create and render a sprite at the given X and Y positions with the spritesheet referred to by the key. The spritesheet should have been preloaded by a previous preload method. This function call in the preload method lets you specify the reference key string, the image to use, and the width and height of each sprite in the sheet:

`this.load.spritesheet('dude', 'assets/player/dude.png', { frameWidth: 32, frameHeight: 48 });`

You can specify different animations in the `create` method for your sprite to use. Setting the repeat to -1 will make the animatiion loop infinitely.

        this.anims.create({

            key: 'left',

            frames: this.anims.generateFrameNumbers('dude', { start: 0, end: 3 }),

            frameRate: 10,

            repeat: -1

        });

Code from: http://phaser.io/tutorials/making-your-first-phaser-3-game/part7
## Groups
This is Phaser's way to handle multiple instances of the same game object type. If you have a lot of similar objects like coins or platforms in your scene, you can operate on all of them at once by adding them to the same group.

If you want all the platforms to be referred to by one variable, do the following:
1. Make the group: `platforms = this.physics.add.staticGroup();`
2. Add instances to the group: `platforms.create(600, 790, 'ground');` (Creates a new platform at position (600, 790))
3. Operate on all platforms at once: `this.physics.add.collider(player, platforms);` (Tests collision between player and every child of platforms)

## Collider and Overlap
These are set up in the `create` method. They are two very similar objects, but they differ in important ways.

The collider will check for collision between the two objects and automatically separate the two physics bodies. If one object is moving into the other object, that counts as a collision.

The overlap is set up in the same way, but it only checks for an overlap between the two bodies and does not try to separate them. If you use `.setPosition()` to move an object on top of another object, that will count as an overlap but not a collision. It's only a collision if one of the objects has a nonzero velocity. The point of the overlap is to call a callback method like `rebound` upon detecting an overlap:

`kickCollider = this.physics.add.overlap(pHitboxes, blocks, null, this.rebound, this);`

This checks for an overlap between any member of pHitboxes and any member of blocks, and then calls the rebound method while passing the overlapping        members of each group:

`rebound(pHitboxes, tile)`

## Tiles
Tiles are an easy way to set up courses with a lighter data representation and a more consistent look. You can easily edit courses with tiles and objects using the software called Tiled, which is found here: https://www.mapeditor.org/ (It's a free download)
You can load up information about a tilemap with this function:

`this.load.tilemapTiledJSON('map', 'assets/courses/coursetest.json');`

It has to be a .json file. If you export your Tiled project as a .json, be sure to rename the file so it ends with .json.
The next three statements are done in the `create` method and will set up the tilemap, add a tileset image to represent a layer from the map, and create the layer using the tileset image.

`map = this.make.tilemap({ key: 'map' });`

`blockTiles = map.addTilesetImage('ground_1x1', 'tiles');`

`blocks = map.createLayer('block', blockTiles, 0, 0);` (Creates the layer at position (0, 0))`

I found it easiest to operate on tiles by their properties, which can be set in Tiled. These next two statements make it so the player only collides with tiles with a true 'solid' value:

`blocks.setCollisionByProperty({ solid: true }, true);`

`tileCollider = this.physics.add.collider(player, blocks);`

This last example is more advanced. It uses the `forEachTile` function to iterate over every tile in the blocks layer and operate on each tile using a lambda function. The properties are indicated with the reference this.properties, and the other instance variables affect the tile's collision. Learn more about Tiles at https://newdocs.phaser.io/docs/3.54.0/Phaser.Tilemaps.Tile.

        blocks.forEachTile((tile) => {

            if (tile.properties.semisolid) {

                tile.collideUp = true;

                tile.collideLeft = false;

                tile.collideRight = false;

                tile.collideDown = false;

                tile.faceLeft = false;

                tile.faceRight = false;

            }

        })

There are many other fine points about the engine that I'd like to tell you about, but this should suffice as an introduction. Please look at the comments I wrote in the source code for more in-context information about Phaser.

Thanks for reading!