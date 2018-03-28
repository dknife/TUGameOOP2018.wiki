``` java

public class multipleFors {
	
	public static void main(String[] argv) {
		
		// 구구단을 출력하자.
		for(int i=2; i<=9; i++) {
			// i단
			for(int j=2; j<=9; j++) {
				// x j
				System.out.print(i + "x" + j + "=" + i*j + " ");
			}
			System.out.println("");
		}
		
	}

}
```