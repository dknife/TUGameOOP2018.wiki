``` java
public class ThreadSyncTest {
	SharedBoard board = new SharedBoard();
	
	public ThreadSyncTest() {
		AddThread th1 = new AddThread("상훈", board);
		AddThread th2 = new AddThread("동헌", board);
		th1.start();
		th2.start();
	}
	public static void main(String[] argv) {
		new ThreadSyncTest();
	}
	
	class SharedBoard {
		int sum;
		public SharedBoard() { sum = 0; }
		int  get()       { return sum; }
		void set(int n)  { sum = n; }
		void print()     { System.out.println(sum); }
		synchronized void add(String name) {
			int n = get();
			System.out.println(name + "got " + n);
			n = n + 1;
			set(n);
			n = get();
			System.out.println(name + "set " + n);
		}
	}
	class AddThread extends Thread {
		String name;
		SharedBoard board;
		
		public AddThread(String name, SharedBoard b ) {
			this.name = name;
			this.board = b;
		}
		
		
		public void run() {
			for(int i=0; i<100; i++) {
				try {
					board.add(name);
					Thread.sleep(0);
					board.print();
				}
				catch(InterruptedException e) {
					return;
				}
			}
		}
	}
}
```