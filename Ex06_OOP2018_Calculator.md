### Calculator.java
``` java

public class Calculator {
	
	protected double add(double a, double b) {
		return a+b;
	}
	protected double add(double a, double b, double c) {
		return a+b+c;
	}
	public double sub(double a, double b) {
		return a-b;
	}
	public double mult(double a, double b) {
		return a*b;
	}
	public double div(double a, double b) {
		return a/b;
	}

}
```

### CalcProj.java
``` java
public class CalcProj {
	
	public static void main(String[] argv) {
		
		Calculator myCalculator = new Calculator();
		double res = myCalculator.add(4,9,100);
		System.out.println(res);
		
		res = myCalculator.mult(12, 23.3412);
		System.out.println(res);
		
	}

}
```