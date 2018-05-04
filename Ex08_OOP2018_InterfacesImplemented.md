#### InterfaceTest.java
``` java
import java.util.Scanner;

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
		Scanner scan = new Scanner(System.in);
		Monster m = new Monster(0,0);
		Player p = new Player(100,100);
		
		while(true) {
			m.show();
			p.show();
			System.out.println("Command for Player: 1.up , 2.down, 3.left, 4.right");
			int direction = scan.nextInt();
			p.move(direction);
			m.chaseTo(p.getX(), p.getY());
		}
		
	}

}
```

#### Player.java
``` java
public class Player implements Character, Controllable {
	int x, y;
	
	public Player(int x, int y) {
		setPosition(x,y);
	}
	public void setPosition(int x, int y) {
		this.x = x; this.y = y;		
	}
	public int getX() {return x;}
	public int getY() {return y;}
	public void show() {
		System.out.println("Player At: " + x + "," + y);		
	}	
	public void move(int direction) {
		switch(direction) {
		case 1:
			this.y += 3;
			break;
		case 2:
			this.y -= 3;			
			break;
		case 3:
			this.x -= 3;
			break;
		case 4: 
			this.x += 3;
			break;
		
		}
		
	}
}
```

#### Monster.java
``` java

public class Monster implements Character, Chaser {
	int x, y;
	
	public Monster(int x, int y) {
		setPosition(x,y);
	}	
	public void setPosition(int x, int y) {
		this.x = x; this.y = y;
	}
	
	public int getX() {return x;}
	public int getY() {return y;}
	public void show() {
		System.out.println("Monster At : " + x + "," + y);
	}
	public void chaseTo(int x, int y) {
		int idx, idy;
		double dx = idx = x - this.x;
		double dy = idy = y - this.y;
		double len = Math.sqrt(dx*dx+dy*dy);
		dx = 10.0*dx/len;
		dy = 10.0*dy/len;
		if(dx>idx) dx = idx;
		if(dy>idy) dy = idy;
		this.x += dx;
		this.y += dy;	
		if (this.x == x && this.y == y) {
			System.out.println("Gotcha!");
		}
	}
}

```