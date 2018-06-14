``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class ThreadFlagTest extends JFrame {
	
	
	public ThreadFlagTest() {
		setTitle("Thread Flag Test");
		setSize(500,500);
		setDefaultCloseOperation(EXIT_ON_CLOSE);		
		setVisible(true);
		Container c = getContentPane();
		
		myThread th = new myThread(c);
		
		c.addMouseListener(
				new MouseAdapter() {
					@Override
					public void mousePressed(MouseEvent e) {
						th.finish();
					}
				}
		);
		
		
		th.start();
	}
	
	public static void main(String[] argv) {
		new ThreadFlagTest();
	}
	
	class myThread extends Thread {
		Container container;
		boolean flag = false;
		
		myThread(Container c) {
			container = c;
		}
		
		public void finish() {
			// 깃발을 든다
			flag = true;
		}
		
		public void run() {
			
			while(true) {	
				JLabel label = new JLabel("java");
				int x = (int) (Math.random()*container.getWidth());
				int y = (int) (Math.random()*container.getHeight());
				label.setLocation(x,y);
				label.setSize(300, 50);
				try {
					Thread.sleep(3);
					container.add(label);
					container.repaint();
					if (flag) {
						container.removeAll();
						label = new JLabel("finished");
						x = (int) (Math.random()*container.getWidth());
						y = (int) (Math.random()*container.getHeight());
						label.setLocation(x,y);
						label.setSize(300, 50);
						container.add(label);
						
						return;
					}
				}
				catch(InterruptedException e) {
					return;
				}
			}
		}
	}
}

```