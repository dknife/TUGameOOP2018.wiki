#### TimerThreadTest.java
``` java

public class ThreadTest {
	
	public static void main(String[] argv) {
		TimerThread th = new TimerThread();
		th.start();
	}

}
```

#### TimerThread.java
``` java
import java.lang.*;

public class TimerThread extends Thread {
	double eTime = 0.0;
	public void run() {
		while(true) {
			System.out.println("Elapsed Time:" + eTime);
			try {
				sleep(10);
				eTime+=0.01;
			}
			catch(InterruptedException e) {
				return;				
			}
		}
	}
}
```