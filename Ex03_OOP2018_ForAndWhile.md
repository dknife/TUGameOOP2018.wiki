``` java
import java.util.Scanner;

public class SumWithFor {
	
	public static long sumFor(long start, long end) {
		long result = 0;		
		for(long i=start; i<=end; i++) {
			result += i;
		}
		return result;
	}
	public static long sumWhile(long start, long end) {
		long result = 0;
		
		long i = start;
		while(i<=end) {
			result += i;
			i++;
		}
		return result;
	}

	public static void main(String[] argv) {
		Scanner myScanner = new Scanner(System.in);
		System.out.println("Enter a number");
		long n = myScanner.nextLong();
		System.out.println("Entered number: " + n);
		long result = sumFor(1, n);
		System.out.println("Sum from 1 to "+n+" is :"+ result);
		result = sumWhile(1, n);
		System.out.println("Sum from 1 to "+n+" is :"+ result);
	}
}

```