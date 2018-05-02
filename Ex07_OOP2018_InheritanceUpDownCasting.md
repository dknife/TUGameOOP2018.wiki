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
		
		Point point = new ColorPoint(1,2);		
		
		((ColorPoint)point).setColor("blue");
		point.show();
		
		ColorPoint cp = new ColorPoint("red");
		
		System.out.println("point is the instance of ");
		if (point instanceof Point) System.out.println("Point");
		if (point instanceof ColorPoint) System.out.println("ColorPoint");
		
		System.out.println("cp is the instance of ");
		if (cp instanceof Object) System.out.println("object");
		if (cp instanceof Point) System.out.println("Point");
		if (cp instanceof ColorPoint) System.out.println("ColorPoint");
		
	}
}

```