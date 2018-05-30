#### RunnableTest.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class RunnableTest extends JFrame {
	
	public RunnableTest() {
		this.setTitle("Runnable Test");
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setSize(500, 500);
		Container c = getContentPane(); 
		c.setLayout(new FlowLayout()); 
		JLabel timerLabel = new JLabel("0"); 
		timerLabel.setFont(new Font("Gothic", Font.ITALIC, 80)); 
		c.add(timerLabel);
		
		TimerRunnable tr = new TimerRunnable(timerLabel);
		Thread th = new Thread(tr);
		th.start();
		
		this.setVisible(true);
	}
	public static void main(String[] argv) {
		new RunnableTest();
	}
	

}

```

#### TimerRunnable.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class TimerRunnable implements Runnable {
	JLabel label;
	int n = 0;
	
	public TimerRunnable(JLabel label) {
		this.label = label;
	}
	
	public void run() {
		
		while(true) {
			try {
				label.setText(Integer.toString(n));
				Thread.sleep(1000);
				n++;
			}
			catch(InterruptedException e) {
				return;
			}
		}
		
	}
}

```