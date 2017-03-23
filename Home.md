# WIKI
## Basic stuffs
Once you've set up you're project with the game engine, you can create a game : [How to set up a basic game ?](https://github.com/t0mm4rx/GameEngine-v.2/wiki/How-to-setup-a-basic-game-%3F)

Next, you can add game objects. Game objects has components such as SpriteRenderer, Bodies, Lights...
[Game objects documentation](https://github.com/t0mm4rx/GameEngine-v.2/wiki/Game-objects)
[Components documentation](https://github.com/t0mm4rx/GameEngine-v.2/wiki/Components)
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
### Keyboard
You can check if a key is pressed with :
```java
if (Keys.isKeyPressed(19))
    System.out.println("Up !");
```
Keycodes are [here](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/Input.Keys.html).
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
### Tweening (aka interpolation or easing)
The game engine has an integrate tweening system. The Game class has a TweenManager, wich can be call to launch tweens :
```java
GameObject text;
    public void show() {
        //Creating a text game object
        text = new GameObject(new Transform(Game.center));
        text.addComponent(new Text(text, "Tweening demo !", Color.WHITE));
        add(text);
        //Set the alpha to 0
        ((Text) text.getComponentByClass("Text")).getColor().a = 0f;
        //Create a tween named "Alpha", with start value of 0, wich change to 1, in 3 seconds, no delay and doesn't repeat
        Game.tweenManager.goTween(new Tween("Alpha", Tween.LINEAR_EASE_NONE, 0f, 1f, 3f, 0f, false));
        //Create a second tween named "Alpha" also, wich starts from 1 and change in direction of -1, in 3 seconds and with 3 seconds of delay
        Game.tweenManager.goTween(new Tween("Alpha", Tween.LINEAR_EASE_NONE, 1f, -1f, 3f, 3f; false));
        Game.tweenManager.goTween(new Tween("Y", Tween.CUBE_EASE_INOUT, 0, 1f, 2f, 0f, false));
    }

    public void update() {
        //Set the alpha of the text by the "Alpha" tween value
        ((Text) text.getComponentByClass("Text")).getColor().a = Game.tweenManager.getValue("Alpha");
        //Set the y of the text by the "Y" tween
        text.getTransform().getPosition().y = Game.tweenManager.getValue("Y") * Gdx.graphics.getHeight() / 2;
    }
```
### Wait and do
You can use the Game.waitAndDo(float waitFor, Callable action) function to wait an amount of time before doing an action
### Lights
Screen have an rayHandler object, wich can be activate with the method areLightsEnabled(boolean b). Next you can use the Box2DLights stuffs. To change the ambiance light :
```java
    areLightsEnabled(true);
    getRayHandler().setAmbientLight(1f, 1f, 1f, .03f);
```
### Fade screen
You can call fadeIn(float duration) et fadeOut(float duration) in a screen for smooth transitions.
### Collision detection
You can handle collisions between Bodies : 
```java
        new CollisionsManager(new CollisionsListener() {
            public void collisionEnter(AbstractGameObject a, AbstractGameObject b, Contact contact) {
                System.out.println("Col starts");
            }

            public void collisionEnd(AbstractGameObject a, AbstractGameObject b, Contact contact) {
                System.out.println("Col ends");
            }
        });
```
### Import map
You can draw a map with any drawing soft. Next : 
```java
//The second argument is the tile width and height
MapReader.parse(Gdx.files.internal("level.png"), 64, new MapInterface() {
            //This function will be called on any none-transparent pixel of the map image
            public void onPixel(Color color, float x, float y) {
                if (color.r == 0f && color.g == 0f && color.b == 0f) {
                    add(new Wall(new Transform(new Vector2(x, y)), 64, 64));
                }
                if (color.r == 1f && color.g == 1f && color.b == 0f) {
                    add(new Coin(new Transform(new Vector2(x, y))));
                }
            }
        });
```