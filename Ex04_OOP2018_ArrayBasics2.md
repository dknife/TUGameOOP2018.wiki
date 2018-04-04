``` java

public class ArrayAvg {
	
	public static void main(String[] arg) {
		int[] intArr = {1, 3, 5, 6, 8, 9, 12, 4, 2, 7};
		
		
		// average
		int sum=0;
		for(int e : intArr) {
			sum += e;
		}
		System.out.println("average = " + ((float) sum)/intArr.length);				
	}
}

```