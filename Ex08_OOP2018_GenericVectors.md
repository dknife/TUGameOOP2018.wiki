#### VectorText.java
``` java
import java.util.*;


public class VectorTest {
	public static void main(String[] argv) {
		Vector<Integer> myV = new Vector<Integer>();
		myV.add(1);
		myV.add(2);
		int s = myV.size();
		System.out.println("size of the vector :" +s);
		
		for(int i=0; i<s; i++) {
			int value = myV.get(i);
			System.out.println(value);
		}
		
		Vector<String> stringV = new Vector<String>();
		Scanner myScanner = new Scanner(System.in);
		System.out.println("Input your strings");
		String inputString;
		while( !(inputString = myScanner.next()).equals("end") ) {
			stringV.add(inputString);
		}
		
		s = stringV.size();
		for(int i=0; i<s; i++) {
			System.out.println(stringV.get(i));
		}
		
		
	}
}
```