#### MyFrame.java
``` java
import java.util.*;
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;


public class MyFrame extends JFrame {
	
	public MyFrame() {
		this.setTitle("Event Listener");
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		this.setSize(1024, 1024);
		this.setVisible(true);
	}
	
	public static void main(String[] argv) {
		MyFrame myWindow = new MyFrame();
		Container con = myWindow.getContentPane();
		con.setLayout(new FlowLayout());
		JButton myButton = new JButton("Action");
		con.add(myButton);
		
		MyActionListener aListener = new MyActionListener();
		myButton.addActionListener(aListener);
	}

}
```

#### MyActionListener.java
``` java
import java.util.*;
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MyActionListener implements ActionListener {
	public void actionPerformed(ActionEvent e) {
		System.exit(0);
	}
}
```