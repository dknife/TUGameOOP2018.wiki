#### RunnableLabelTest.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class RunnableLabelTest extends JFrame {
	public RunnableLabelTest() {
		this.setTitle("Flickering Label");
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setSize(500, 500);
		
		Container c = this.getContentPane();
		c.setLayout(new FlowLayout());
		
		c.add(new JLabel("안 깜빡"));
		c.add(new MyFlickeringLabel("깜빡"));
		
		this.setVisible(true);
		
	}
	
	public static void main(String[] argv) {
		new RunnableLabelTest();
	}

}

```

#### MyFlickeringLabel.java
``` java
import java.awt.*;
import javax.swing.*;

public class MyFlickeringLabel extends JLabel implements Runnable {
	boolean bYellow = true;
	public MyFlickeringLabel(String s) {		
		super(s);
		this.setOpaque(true);
		Thread th = new Thread(this);
		th.start();
	}
	
	public void run() {
		while(true) {
			if(bYellow) {
				this.setBackground(Color.YELLOW);
			}
			else {
				this.setBackground(Color.GREEN);
			}
			try {
				Thread.sleep(500);
				bYellow = bYellow?false:true;
			}
			catch (InterruptedException e) {
				return;
			}
		}
	}
}

```