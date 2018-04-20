``` java


public class CCircle {
	// member variable - member fields - properties (속성)
	public double radius;
	public String name;
	
	// methods - member function - behaviors (행동들)
	public CCircle() {  // 생성자 Constructor  ** 생성자는 반환값 형을 지정하지 않음
		radius = 1.0;
		name = "Circle";
	}
	public CCircle(String newName, double r) {
		radius = r;
		name = newName;
	}
	public void setName(String inputName) {
		name = inputName;
	}
	public void setRadius(double r) {
		radius = r;
	}
	public double area() {
		return 3.141592*radius*radius;
	}
	public void info() {
		System.out.println("Circle info: "+name+" with radius "+radius);
	}
	
	public static void main(String[] arg) {
		CCircle circle1, circle2;
		circle1 = new CCircle("A", 2.0);
		circle2 = new CCircle("B", 3.0);
		circle1.info();
		circle2.info();
		System.out.println("Total area = "+(circle1.area()+circle2.area()));
	}

}

```