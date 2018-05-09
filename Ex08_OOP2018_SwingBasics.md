``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class SwingStart extends JFrame {
	public SwingStart() {
		this.setTitle("My first window!");
		this.setSize(300, 300);
		setVisible(true);
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
	}
	
	public static void main(String[] argv) {		
		SwingStart frame = new SwingStart();
		
		// add button
		frame.setContentPane(new JPanel());
		frame.getContentPane().setLayout(new BorderLayout());
		
		JButton myButton1 = new JButton("btn1");
		JButton myButton2 = new JButton("btn2");
		JButton myButton3 = new JButton("btn3");
		frame.add(myButton1);
		frame.add(myButton2);
		frame.add(myButton3);
		
		
	}
		
}
```