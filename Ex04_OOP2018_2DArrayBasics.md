``` java

public class TwoDArray {
	
	public static void main(String[] a) {
		double scores[][] = new double[4][2];
		scores[0][0] = 2.2;
		scores[0][1] = 2.9;
		scores[1][0] = 1.2;
		scores[1][1] = 3.1;
		scores[2][0] = 3.7;
		scores[2][1] = 4.0;
		scores[3][0] = 3.5;
		scores[3][1] = 3.6;
		
		int totalSemesters = 8;
		int totalYears = 4;
		int semester = 2;
		
		double sum = 0.0;
		for(int i=0; i<totalYears; i++) {
			for (int j=0; j<semester; j++) {
				sum += scores[i][j];
			}
				
		}
		double average = sum / totalSemesters;
		System.out.println("average =" + average);
	}

}
```