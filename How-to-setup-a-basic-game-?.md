The basic game code is :
```java
package fr.tommarx.gameenginetest;

import fr.tommarx.gameengine.Game.Game;

public class GameClass extends Game {

    public void init() {
        setScreen(new TestScreen(this));
    }
}
```
And the screen code :
```java
package fr.tommarx.gameenginetest;

import fr.tommarx.gameengine.Game.Game;
import fr.tommarx.gameengine.Game.Screen;

public class TestScreen extends Screen{

    public TestScreen(Game game) {
        super(game);
    }

    public void show() {

    }

    public void update() {

    }

}
```