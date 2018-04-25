``` java


public class StudentExample {
	// 특징 : field
	public String name;
	
	// 행위 : method
	public StudentExample() {
		name = "None";
	}
	public StudentExample(String n) {
		name = n;
	}
	
	public void printName() {
		System.out.println(name);		
	}
	
	public static void main(String[] argv) {
		// 객체를 가리킬 준비. 레퍼런스 변수 생성
		StudentExample a, b;
		// 객체를 실제로 생성하고, 그 위치를 레퍼런스 변수에 지정
		a = new StudentExample();
		b = new StudentExample("Wang");
		a.printName();
		b.printName();
	}	
}


```