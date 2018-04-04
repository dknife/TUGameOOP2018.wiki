``` java

public class TwoDArray {
	
	public static void main(String[] a) {
		double scores[][] = { 
				{2.2, 2.9}, 
				{1.2, 3.1},
				{3.7, 4.0, 3.5},	
				{3.5, 3.6} };

		
		double sum = 0.0;
		int nSem = 0;
		for(double X[] : scores) {
			for (double e : X) {
				sum += e;
				nSem ++;
			}
				
		}
		double average = sum / nSem;
		System.out.println("average =" + average);
	}

}
```