### StaticSample.java
``` java
public class StaticSample {
	int n;
	static int StaticVar;
	
	void printInfo() {
		System.out.println(n + ":" + StaticVar);
	}
}
```

### StaticEx.java
``` java
public class StaticEx {
	public static void main(String[] argv) {
		StaticSample.StaticVar = 10;
		StaticSample v1 = new StaticSample();
		StaticSample v2 = new StaticSample();
		v1.n = 5; v1.StaticVar = 1;
		v2.n = 50; v2.StaticVar = 2;
		v1.printInfo();
		v2.printInfo();
		System.out.println("static = " + StaticSample.StaticVar);
	}
}

```