# WIKI
## Basic stuffs
Once you've set up you're project with the game engine, you can create a game : [How to set up a basic game ?](https://github.com/t0mm4rx/GameEngine-v.2/wiki/How-to-setup-a-basic-game-%3F)

Next, you can add game objects. Game objects has components such as SpriteRenderer, Bodies, Lights...
[Game objects documentation](https://github.com/t0mm4rx/GameEngine-v.2/wiki/Game-objects)
## Useful things
### Debug mode
A debug mode is available. To enable it, set Game.debugging to true. You can log informations in the left-upper corner with the Game.debug(int line, String message) method. Debug mode will show the Box2D bodies (usefull to check the colliders). Exemple (in a screen) :
```java
 public void update() {
            //Log DEBUG MODE on first line and FPS on the second
            Game.debug(1, "DEBUG MODE");
            Game.debug(2, "FPS : " + Gdx.graphics.getFramesPerSecond());
            //Enable/disable debug mode when pressing D
            if (Gdx.input.isKeyJustPressed(Input.Keys.D)) {
                Game.debugging = !Game.debugging;
            }
        }
```
### Layouts
Layouts can be used to render game objects by priority. Exemple :
```java
    GameObject background = new GameObject(new Transform(new Vector2(100, 100)));
    background.addComponent(new SpriteRenderer(background, Gdx.files.internal("background.jpg")));
    background.setLayout(0);
    //We can also set the scrolling speed to create a parallax effect
    background.setScrollingSpeed(0.2);
    add(background);
    GameObject player = ...;
    player.setLayer(1);
    //Player will be rendered after the background so background will be behind.
```