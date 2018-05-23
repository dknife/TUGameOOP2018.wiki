``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class CheckBoxes extends JFrame {
	CheckBoxes() {
		setTitle("Check Boxes");
		setDefaultCloseOperation(EXIT_ON_CLOSE);
		setSize(300, 200);
		
		
		JCheckBox cb1 = new JCheckBox("사과", true);
		JCheckBox cb2 = new JCheckBox("단감");
		ImageIcon icon = new ImageIcon("./icon.png");
		ImageIcon checkedIcon = new ImageIcon("./scream.png");
		JCheckBox cb3 = new JCheckBox(icon);
		cb3.setSelectedIcon(checkedIcon);
		Container c = this.getContentPane();
		c.setLayout(new FlowLayout());
		c.add(cb1);
		c.add(cb2);
		c.add(cb3);
		
		setVisible(true);
	}
	
	public static void main(String[] argv) {
		new CheckBoxes();
	}
}

```