``` java
import java.util.Scanner;

public class Ex0321_BMI {
	
	
	static float computeBMI(float weight, float height) {
		return weight/(height*height);
	}
	static String decision(float bmi) {
		if(bmi>= 35.0) return "고도 비만";
		else if(bmi>30) return "중도 비만";
		else if(bmi>25) return "경도 비만";
		else if(bmi>23) return "과체중";
		else if(bmi>18.5) return "정상";
		else return "저체중";				
	}
	
	public static void main(String arg[]) {
		Scanner scan = new Scanner(System.in);
		
		System.out.println("귀하의 성함, 키, 몸무게를 입력하세요");
		String name = scan.next();
		float height = scan.nextFloat();
		float weight = scan.nextFloat();
		float bmi = computeBMI(weight, height);
		
		String dec = decision(bmi);
		System.out.println(name + "씨 당신은 "+ dec + "입니다.");
	}
}

```