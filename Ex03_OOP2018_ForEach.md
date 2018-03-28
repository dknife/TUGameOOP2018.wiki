``` java

public class ArrayTest {

	static int array[] = {4,6,2,7,9,10,5,1, 100};
	
	static void printArray(int[] a) {
		System.out.println(a.length);
		
		// for each
		for(int e : a) {
			System.out.print(e+" ");
		}
		
		//for(int i=0; i<a.length; i++) {
		//	System.out.print(a[i]+" ");
		//}
	}
	
	public static void main(String[] argv) {
		
		printArray(array);
	}
}
```