``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class CheckItemEvent extends JFrame {
	JCheckBox cb[] = new JCheckBox[3];
	JLabel display = new JLabel("Display");
	String checkString[] = {"사과", "배", "체리"};
	
	CheckItemEvent() {
		
		
		
		setTitle("Check Boxes");
		setDefaultCloseOperation(EXIT_ON_CLOSE);
		setSize(300,500);
		
		Container con = this.getContentPane();
		con.setLayout(new FlowLayout());
		
		MyItemListener listener = new MyItemListener();
		for(int i=0; i<cb.length; i++) {
			cb[i] = new JCheckBox(checkString[i]);
			con.add(cb[i]);
			cb[i].addItemListener(listener);
		}		
		con.add(display);
		setVisible(true);		
	}
	
	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			JCheckBox item = (JCheckBox) e.getItem();
			int idx = 0;
			String selection;
			
			for(int i=0;i<cb.length; i++) {
				if (item == cb[i]) idx = i;
			}
			selection = (e.getStateChange()==ItemEvent.SELECTED)?"선택":"해제";
			display.setText(checkString[idx] + "가 " + selection + "되었습니다." );
		}
		
	}
	
	public static void main(String[] argv) {
		new CheckItemEvent();
	}

}
```