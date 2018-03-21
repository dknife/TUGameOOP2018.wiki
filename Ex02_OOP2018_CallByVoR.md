``` java


public class CallByVorR {
	
	static int increase(int value) {
		value += 1;
		return value;
	}
	
	static String change(String str) {
		str = str + " 바보";
		return str;
	}
	
	static int[] deleteFirst(int[] ar) {
		ar[0] = 0;
		return ar;
	}
	
	public static void main(String[] arg) {
		int a=5;
		int b;
		
		b = increase(a);
		System.out.println("result :" + a + "," + b);
		
		String name;
		name = "강영민";
		String newName = change(name);
		
		System.out.println("누구냐?" +  name + "," + newName);
		
		int array[] = {1,2,3,4};
		int newArray[];
		newArray = deleteFirst(array);
		
		System.out.println("배열" + array[0] + array[1] + "이 -> " + newArray[0] + newArray[1]);
	}

}

```