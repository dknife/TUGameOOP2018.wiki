``` java

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class GridLayoutTest extends JFrame {
	
	public GridLayoutTest() {
		this.setTitle("Grid Layout");
		this.setSize(500, 500);
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setVisible(true);
	}
	
	public static void main(String[] argv) {
		GridLayoutTest frame = new GridLayoutTest();	
		
		Container con = frame.getContentPane();
		con.setLayout(new GridLayout(4,2));
		con.add(new JLabel("Name"));		
		con.add(new JTextField());
		con.add(new JLabel("Number"));
		con.add(new JTextField());
		con.add(new JLabel("Dept."));
		con.add(new JTextField());
		con.add(new JLabel("Class"));
		con.add(new JTextField());
	}

}
```