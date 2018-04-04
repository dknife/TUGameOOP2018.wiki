``` java


public class ArrayAvg {
	
	public static void main(String[] arg) {
		int intArr[];
		intArr = new int[10000];
		for(int i=0; i<intArr.length; i++) {
			intArr[i] = i+1;
		}
		
		// average
		int sum=0;
		for(int i=0; i<intArr.length; i++) {
			sum += intArr[i];
		}
		System.out.println("average = " + ((float) sum)/intArr.length);				
	}
}

```