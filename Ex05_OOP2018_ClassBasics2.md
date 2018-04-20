``` java


public class CStudent {
	String name;
	float Korean;
	float Math;
	float English;
	float Science;
	
	public CStudent() {
		name = "Student";
		Korean = Math = English = Science = 0.0f;
	}
	public CStudent(String newName, float K, float M, float E, float S) {
		name = newName;
		Korean = K;
		Math = M;
		English = E;
		Science = S;
	}
	public void info() {
		System.out.println(name +":" + Korean + "," + Math + "," + English + "," + Science);
		
	}
	public double getAvg() {
		return 0.25*(Korean+Math+English+Science);
	}
	
	public static void main(String[] arg) {
		CStudent ymkang = new CStudent("Kang Young-Min", 50.0f, 21.3f, 34.3f, 65.3f);
		ymkang.info();
		System.out.println("average = " + ymkang.getAvg());
	}

}

```