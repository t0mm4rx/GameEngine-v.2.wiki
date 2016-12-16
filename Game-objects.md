# Create a simple object
In a screen's show method :
```java
        //Creating the game object, with a Transform object, that contains position, rotation, and scale
        GameObject background = new GameObject(new Transform(new Vector2(500, 500)));
        //Adding a SpriteRenderer component, that draw an image
        background.addComponent(new SpriteRenderer(background, Gdx.files.internal("background.jpg")));
        //Getting this component and tell it to fit 100% of height
        background.getSpriteRenderer().scaleHeight(100);
        //Adding the game object to the screen. addInHUD(GameObject) adds the game object in the HUD, so it will not follow camera movements. Just add(GameObject) to normaly add a game object
        addInHUD(background);
```
# Create a complex object