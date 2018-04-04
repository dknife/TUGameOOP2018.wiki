``` java


public class Arguments {

	public static void main(String[] arg) {
		
		if(arg.length<3) return;
		
		double operand1 = Double.parseDouble(arg[0]);
		double operand2 = Double.parseDouble(arg[2]);
		double result=0.0;
		if(arg[1].equals("+")) result=operand1+operand2;
		else if(arg[1].equals("-")) result=operand1-operand2;
		else if(arg[1].equals("x")) result=operand1*operand2;
		else if(arg[1].equals("/")) result=operand1/operand2;
		else {
			System.out.println("Invalid operation");
			return;
		}
		System.out.println(result);
		
		
	}
}
```