#### AbstractClass.java
``` java
public class AbstractClass {
	
	public static void main(String[] argv) {
		Shape s1 = new Circle(1,1, 0.4);
		Shape s2 = new Rect(2,3, 3,4);
		
		s1.show();
		s1.area();
		
		s2.show();
		s2.area();
	}

}
```

#### Circle.java
``` java

public class Circle extends Shape {
	double r;
	double x, y;

	public Circle(double x, double y, double r) {
		this.r = r;
		this.x = x; this.y = y;
	}
	public void show() {
		System.out.println("Circle: (" + x + "," + y + ") : radius = " + r);
	}
	public void area() {
		System.out.println("Circle Area = " + r*r*3.141592);
	}
}
```

#### Rect.java
``` java

public class Rect extends Shape {
	double x,y;
	double w,h;
	
	public Rect(double x, double y, double w, double h) {
		this.x = x; this.y = y;
		this.w = w; this.h = h;
	}
	public void show() {
		System.out.println("Rect: (" + x + "," + y + ") : width = " + w + "height = " + h);
	}
	public void area() {
		System.out.println("Rect Area = " + w*h);
	}
	

}
```