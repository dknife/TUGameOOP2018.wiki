``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MouseTest extends JFrame {

	private JLabel label = new JLabel("Hello");
	
	private class MyMouseHandler implements MouseListener {
		public void mousePressed(MouseEvent e) {
			label.setLocation(e.getX(), e.getY());
		} 
		public void mouseReleased(MouseEvent e) {}
		public void mouseClicked(MouseEvent e) {} 
		public void mouseEntered(MouseEvent e) {} 
		public void mouseExited(MouseEvent e) {}
	}
	
	
	public MouseTest() {
		setTitle("Mouse Test");
		
		Container con = this.getContentPane();
		con.setLayout(null);
		con.add(label);
		
		con.addMouseListener(new MyMouseHandler());
		label.setSize(50,20);
		label.setLocation(30,30);
		
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		setSize(500,500);		
		setVisible(true);		
	}
	
	public static void main(String[] argv) {
		new MouseTest();
	}

}
```