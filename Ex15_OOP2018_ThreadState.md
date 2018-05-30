#### TimerThread.java
``` java
import java.lang.*;

public class TimerThread extends Thread {
	
	public void run() {
		while(true) {
			
			System.out.println("Thread Info -  ");
			String name = Thread.currentThread().getName();
			long id = Thread.currentThread().getId();			
			int priority = Thread.currentThread().getPriority();
			Thread.State s = Thread.currentThread().getState();
			System.out.println("Name: "+name + ", ID: " + id);
			System.out.println("pri: "+priority + ", state: " + s);
			
			try {
				sleep(10000);
				
			}
			catch(InterruptedException e) {
				return;				
			}
		}
	}
}
```

#### TreadTest.java

``` java

public class ThreadTest {
	
	public static void main(String[] argv) {
		
		
		TimerThread th = new TimerThread();
		th.start();
		
		while(true) {			
			
			System.out.println("thread info checked by main -  ");
			Thread.State ts = th.getState();
			System.out.println("state: " + ts);
			
			try {
				Thread.sleep(3000);
			}
			catch(InterruptedException e) {
				return;
			}
		}
	}

}

```
