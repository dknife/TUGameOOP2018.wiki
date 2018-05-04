#### InterfaceTest.java
``` java

// interfaces
interface Character {
	public abstract void setPosition(int x, int y);
	public abstract int getX();
	public abstract int getY();
	public abstract void show();	
}

interface Chaser {
	public abstract void chaseTo(int x, int y);
	
}

interface Controllable {
	public abstract void move(int direction);
}

public class InterfaceTest {
	public static void main(String argv[]) {
		// do nothing
	}

}
```

#### Monster.java
``` java
public class Monster implements Character, Chaser {

	public void setPosition(int x, int y) {}
	public int getX() {return 1;}
	public int getY() {return 1;}
	public void show() {}
	public void chaseTo(int x, int y) {}
}
```

#### Player.java
``` java
public class Player implements Character, Controllable {
	
	public void setPosition(int x, int y) {}
	public int getX() {return 1;}
	public int getY() {return 1;}
	public void show() {}
	public void move(int direction) {}
}
```