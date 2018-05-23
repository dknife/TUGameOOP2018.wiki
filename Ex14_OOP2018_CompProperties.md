``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class CommonMethods extends JFrame {
	
	public CommonMethods() {
		this.setTitle("methods test");
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setSize(300, 300);
		this.setVisible(true);		
		
		JButton btn1 = new JButton("Magenta on Yellow");
		JButton btn2 = new JButton("Disabled button");
		JButton btn3 = new JButton("Print coord of this button");
		Container c = this.getContentPane();
		c.setLayout(new FlowLayout());
		c.add(btn1);
		c.add(btn2);
		c.add(btn3);
		
		btn1.setForeground(Color.MAGENTA);
		btn1.setBackground(Color.YELLOW);
		btn1.setOpaque(true);
		
		btn2.setEnabled(false);
		
		btn3.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				JButton btn = (JButton) e.getSource();
				JFrame frame = (JFrame) btn.getTopLevelAncestor();
				frame.setTitle(btn.getX() + "," + btn.getY());
			}
		});
				
	}
	
	public static void main(String[] argv) {
		new CommonMethods();
	}

}
```