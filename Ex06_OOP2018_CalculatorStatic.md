### Calculator.java
``` java

public class Calculator {
	
	private Calculator() {
		
	}
	
	protected static double add(double a, double b) {
		return a+b;
	}
	protected static double add(double a, double b, double c) {
		return a+b+c;
	}
	public static double sub(double a, double b) {
		return a-b;
	}
	public static double mult(double a, double b) {
		return a*b;
	}
	public static double div(double a, double b) {
		return a/b;
	}

}
```

### CalcProj.java
``` java
public class CalcProj {
	
	public static void main(String[] argv) {
		
		double res = Calculator.add(4,9,100);
		System.out.println(res);
		
		res = Calculator.mult(12, 23.3412);
		System.out.println(res);
		
	}

}
```