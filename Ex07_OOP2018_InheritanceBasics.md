### Point.java
``` java
public class Point {
	// fields
	private int x, y;
	
	// methods
	public void set(int x, int y) {
		this.x = x;
		this.y = y;
	}
	public void show() {
		System.out.println(x+","+y);
	}
}
```

### ColorPoint.java
``` java
public class ColorPoint extends Point {
	private String color;
	
	public void setColor(String color) {
		this.color = color;
	}
	
	public void show() {
		System.out.print(color+ ": ");
		super.show();
	}

}
```

### InheritanceEx.java
``` java
public class InheritanceEx {
	public static void main(String[] argv) {
		Point p1 = new Point();
		ColorPoint p2 = new ColorPoint();
		
		p1.set(1, 2);
		p2.set(3, 2);
		p2.setColor("red");
		p1.show();
		p2.show();
		
	}
}
```