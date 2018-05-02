### Point.java
``` java

public class Point {
	// fields
	private int x, y;
	
	// methods
	// constructors
	public Point() {
		System.out.println("내가 동작했지롱");
	}
	
	public Point(int x, int y) {
		this.x = x; this.y = y;
	}
	
	// general behaviors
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
	
	public ColorPoint(String color) {
		this.color = color;
	}
	public ColorPoint(int x, int y) {
		super(x,y);
	}
	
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
		
		ColorPoint p = new ColorPoint(1,2);
		p.setColor("blue");
		p.show();
		
	}
}

```