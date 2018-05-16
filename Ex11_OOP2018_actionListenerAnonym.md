``` java
import java.util.*;
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;


public class MyFrame extends JFrame {
	
	// my action listener class
	private class MyActionListener implements ActionListener {
		public void actionPerformed(ActionEvent e) {
			JButton btn = (JButton) e.getSource();
			if (btn.getText().equals("Action")) {
				btn.setText("액션");
			}
			else {
				btn.setText("Action");
			}				
		}		
	}
	
	public MyFrame() {
		this.setTitle("Event Listener");
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setSize(1024, 1024);
		this.setVisible(true);
		Container con = this.getContentPane();
		con.setLayout(new FlowLayout());
		JButton myButton = new JButton("Action");
		con.add(myButton);
		JButton exitBtn = new JButton("Exit");
		con.add(exitBtn);
				
		MyActionListener al = new MyActionListener();
		myButton.addActionListener(al);
		exitBtn.addActionListener(
				new ActionListener() {
					public void actionPerformed(ActionEvent e) {System.exit(0);}
				});
	}
	
	public static void main(String[] argv) {
		new MyFrame();		
	}

}
```