``` java
import java.util.*;
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class KeyTest extends JFrame {
	
	private JLabel [] KeyLabels;
	
	private class MyMouseListener extends MouseAdapter {
		public void mouseEntered(MouseEvent e) {
			Container c = (Container) e.getSource();
			c.setFocusable(true);
			c.requestFocus();
			c.setBackground(Color.YELLOW);
			
		}
		public void mouseExited(MouseEvent e) {
			Container c = (Container) e.getSource();
			c.setFocusable(false);
			c.setBackground(Color.DARK_GRAY);
		}
	}
	private class MyKeyListener extends KeyAdapter {
		public void keyPressed(KeyEvent e) {
			int code = e.getKeyCode();
			char kChar = e.getKeyChar();
			KeyLabels[0].setText(Integer.toString(code));
			KeyLabels[1].setText(Character.toString(kChar));
			KeyLabels[2].setText(e.getKeyText(code));
			
			Container c = (Container) e.getSource();
			
			if( kChar == '1') {  // 1 -> yellow				
				c.setBackground(Color.YELLOW);
			}
			else if (code == KeyEvent.VK_F1 ){ // f1 --> green
				c.setBackground(Color.GREEN);
			}
		}
	}
	
	public KeyTest() {
		setTitle("Key Test");		
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setSize(500, 256);
		this.setVisible(true);
		
		KeyLabels = new JLabel[3];
		KeyLabels[0]= new JLabel("KeyCode");
		KeyLabels[1]= new JLabel("KeyChar");
		KeyLabels[2]= new JLabel("KeyText");
		
		Container c = this.getContentPane();
		c.setLayout(new FlowLayout());		
		c.addMouseListener(new MyMouseListener());
		c.addKeyListener(new MyKeyListener());
		
		for (JLabel l : KeyLabels ) {
			c.add(l);
			l.setOpaque(true);
			l.setBackground(Color.LIGHT_GRAY);
		}
		
		c.setFocusable(false);
		c.setBackground(Color.DARK_GRAY);		
	}
	
	public static void main(String[] argv) {
		new KeyTest();
	}

}
```