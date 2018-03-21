``` java

import java.util.Scanner; 

public class ScannerTest {
	public static void main(String[] arg) {
		Scanner myScanner = new Scanner(System.in);
		
		System.out.println("이름 도시 나이 체중 독신여부를 입력하시오");
		// 강영민 부산 49 103.5 true
		String name = myScanner.next();
		String city = myScanner.next();
		int age = myScanner.nextInt();
		float weight = myScanner.nextFloat();
		boolean married = myScanner.nextBoolean();
		
		myScanner.close();
		
		System.out.println(name + "("+weight+"kg)" + "in" + city + "is" + age + " years old");
		
		
		
		
		
	}

}

```