``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class Labels extends JFrame {
	
	Labels() {
		setTitle("labes");
		setSize(300, 500);
		setDefaultCloseOperation(EXIT_ON_CLOSE);
		
		
		Container c = this.getContentPane();
		c.setLayout(new FlowLayout());
		
		JLabel label1 = new JLabel("사랑합니다.");
		ImageIcon img = new ImageIcon("./icon.png");
		JLabel label2 = new JLabel(img);
		JLabel label3 = new JLabel("사랑합니다.", img, SwingConstants.CENTER);		
		
		c.add(label1);
		c.add(label2);
		c.add(label3);
		
		setVisible(true);
	}
	
	public static void main(String[] argv) {
		new Labels();
	}

}
```