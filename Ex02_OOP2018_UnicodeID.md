``` java


public class HelloSum {
	
	// sum method (member function)
	static int 더하기(int 첫번째, int 두번째) {
		return 첫번째+두번째;		
	}

	// Main
	public static void main(String[] argv) {
		// 100과 500의 합
		int 합 = 더하기(100,500);
		
		// print out
		System.out.println("합은 = "+ 합);
	}
}


```