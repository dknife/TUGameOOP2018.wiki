``` java

import java.util.Scanner;

public class DynamicArray {
	
	public static void main(String[] a) {
		Scanner input = new Scanner(System.in);
		System.out.println("How many students?");
		int nStud = input.nextInt();
		
		double studentScores[][];
		studentScores= new double[nStud][];
		
		for(int i=0; i<nStud; i++) {
			System.out.println("How many classes for student " + i);
			int nClasses = input.nextInt();
			studentScores[i] = new double[nClasses];
			System.out.println("Enter scores for student "+i);
			for(int j=0; j<nClasses; j++) {
				studentScores[i][j] = input.nextDouble();
			}
		}
		
		for(double[] student : studentScores) {
			for(double score : student) {
				System.out.print(score+",");
			}
			System.out.println("");
		}
	}

}
```

### result 
```
How many students?
3
How many classes for student 0
2
Enter scores for student 0
98.2
90.2
How many classes for student 1
3
Enter scores for student 1
50.6
99.3
79.5
How many classes for student 2
1
Enter scores for student 2
70.9
98.2,90.2,
50.6,99.3,79.5,
70.9,
```