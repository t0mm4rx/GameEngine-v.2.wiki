# Create a simple object
In a screen's show method :
```java
        //Creating the game object, with a Transform object, that contains position, rotation, and scale
        GameObject background = new GameObject(new Transform(new Vector2(500, 500)));
        //Adding a SpriteRenderer component, that draw an image
        background.addComponent(new SpriteRenderer(background, Gdx.files.internal("background.jpg")));
        //Getting this component and tell it to fit 100% of height
        background.getSpriteRenderer().scaleHeight(100);
        //Adding the game object to the screen.
        add(background);
```
# Create a complex object
You can also create a class that will extends AbstractGameObject.
```java
public class Player extends AbstractGameObject {

    BoxBody body;

    public Player(Transform transform) {
        super(transform);
        addComponent(new SpriteRenderer(this, Gdx.files.internal("badlogic.jpg"));
        body = new BoxBody(this, BodyDef.BodyType.DynamicBody);
        addComponent(body);
    }

    protected void update(float delta) {
        //Debug values on the screen if Game.debugging == true
        Game.debug(1, "Velx : " + body.getBody().getLinearVelocity().x);
        Game.debug(2, "Vely : " + body.getBody().getLinearVelocity().y);

        if (Gdx.input.isKeyPressed(Input.Keys.RIGHT)) {
            body.getBody().setLinearVelocity(new Vector2(200, body.getBody().getLinearVelocity().y));
        }

        if (Gdx.input.isKeyPressed(Input.Keys.LEFT)) {
            body.getBody().setLinearVelocity(new Vector2(-200, body.getBody().getLinearVelocity().y));
        }

        if (Gdx.input.isKeyPressed(Input.Keys.UP)) {
            body.getBody().setLinearVelocity(new Vector2(body.getBody().getLinearVelocity().x, 200));
        }

    }
}
```