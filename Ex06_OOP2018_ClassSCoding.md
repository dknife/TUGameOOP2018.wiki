### Student.java 
``` java
public class Student {
	// 특징 : field
		public String name;
		
		// 행위 : method
		public Student() {
			this("None");
		}
		public Student(String name) {
			this.name = name;
		}
		
		public void printName() {
			System.out.println(name);		
		}
}
```

### StudentExample.java
``` java
public class StudentExample {	

	public static void main(String[] argv) {
		// 객체를 가리킬 준비. 레퍼런스 변수 생성
		Student a, b;
		a = new Student();
		b = new Student();
		a.printName();
		b.printName();
	}	
}
```