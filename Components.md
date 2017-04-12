# Components
## Transform
The default component. Do nothing but contains location, scale and rotation. If you want to move, rotate or scale your gameobject, you need call Transform functions.
```java
public Transform (Vector2 position, Vector2 scale, float rotation) {}
public Transform (Vector2 position) {}
public Transform () {}
```
## Sprite renderer
Sprite renderer is the component that display image.
```java
public SpriteRenderer (GameObject go, TextureRegion texture) {}
```
## Bodies
Bodies listen for collisions and add the game object to the physics engine (Box2D).
3 types of bodies : BoxBody, CircleBody and ShapeBody. If isSensor = true, the body will not act as a physical object but will detect collisions (useful for detectors).
```java
public BoxBody(GameObject go, float width, float height, BodyDef.BodyType bodyType, boolean isSensor) {}
public CircleBody(GameObject go, float radius, BodyDef.BodyType bodyType, boolean isSensor) {}
public ShapeBody(GameObject go, Vector2[] vertices, BodyDef.BodyType bodyType, boolean isSensor) {}
```
## Animation manager
Animation manager will contain all animations that the game object require. The game object must have a sprite renderer to use the animation manager. Exemple :
```java
        //In a game object extending class
        //Adding a sprite renderer (required for use the animation manager)
        addComponent(new SpriteRenderer(this, new TextureRegion(new Texture(Gdx.files.internal("player_default.jpg")))));
        //Adding the component to the game object
        animManager = new AnimationManager(this);
        addComponent(animManager);
        //Adding the 'walk_left' animation to the animation manager, with the id 0
        //3rd and 4th params are the cols and the rows of the spritesheet, the 5th is the speed and the last one is the looping option
        animManager.addAnimation(new Animation(this, new Texture(Gdx.files.internal("walk_left.png")), 6, 5, 0.025f, true), 0);
        //Adding the 'walk_right' animation to the animation manager, with the id 1
        animManager.addAnimation(new Animation(this, new Texture(Gdx.files.internal("walk_right.png")), 6, 5, 0.025f, true), 1);
        //Setting the current animation to the walk_left animation
        animManager.setCurrentAnimation(0);
        
        //Get the current anim's id, returns -1 if no animation has been called
        int current = animManager.getCurrentAnimation();
        
        //Set the current animation to null
        animManager.setCurrentAnimation(-1);
```
## Text
Text displays text with BitmapFont.
```java
public Text(GameObject go, String text, Color color) {}
public Text(GameObject go, FileHandle fontFile, String text, Color color) {}
```
## Box renderer
A box renderer simply draw a rectangle of a given color :
```java
public BoxRenderer(GameObject go, float width, float height, Color color) {}
```
## Point light
A light that difuses all around it.
```java
public PointLight(GameObject go, int power, int length, Color color, RayHandler rayHandler) {}
```
## Cone light
A light that diffuse in a cone shape (usefull for lamp) :
```java
public ConeLight(GameObject go, int power, int length, Color color, RayHandler rayHandler, float angle) {}
```
## Particle Manager
You can make a particle effect with the particle manager component :