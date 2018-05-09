``` java

import java.util.HashMap;
import java.util.Scanner;

public class HashMapTest {
	
	public static void main(String[] argv) {
		HashMap<String, String> myHash = new HashMap<String, String>();
		
		myHash.put("apple", "sagwa");
		myHash.put("school", "hakgyo");
		myHash.put("sky", "haneul");
		myHash.put("sea", "bada");
		myHash.put("sand", "morae");
		
		Scanner scan = new Scanner(System.in);
		while(true) {
			String inputString = scan.next();
			if(inputString.equals("quit")) break;
			String value = myHash.get(inputString);
			System.out.println(inputString + ": " + value);
			
		}
		System.out.println("Program Terminated");
		scan.close();
	}
}
```