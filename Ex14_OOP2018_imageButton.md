``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class imgButtonEx extends JFrame {
	
	imgButtonEx() {
		setTitle("labes");
		setSize(300, 500);
		setDefaultCloseOperation(EXIT_ON_CLOSE);
		
		
		Container c = this.getContentPane();
		c.setLayout(new FlowLayout());
		
		ImageIcon icon = new ImageIcon("normal.jpg");
		ImageIcon rolloverIcon = new ImageIcon("rollover.jpg");
		ImageIcon pressedIcon = new ImageIcon("scream.png");
		
		JButton btn = new JButton("Do Not Disturb", icon);
		btn.setRolloverIcon(rolloverIcon);
		btn.setPressedIcon(pressedIcon);
		c.add(btn);
		
		setVisible(true);
	}
	
	public static void main(String[] argv) {
		new imgButtonEx();
	}

}
```