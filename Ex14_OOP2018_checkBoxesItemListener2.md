``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class CheckItemEvent extends JFrame {
	JCheckBox cb[] = new JCheckBox[3];
	JLabel display = new JLabel("Display");
	JLabel sumLabel = new JLabel("합계: ");
	String checkString[] = {"사과", "배", "체리"};
	int values[] = {100, 500, 2000};
	
	CheckItemEvent() {
		
		
		
		setTitle("Check Boxes");
		setDefaultCloseOperation(EXIT_ON_CLOSE);
		setSize(300,500);
		
		Container con = this.getContentPane();
		con.setLayout(new FlowLayout());
		
		con.add(new JLabel("사과 100원, 배 500원, 체리 2000원"));
		
		
		MyItemListener listener = new MyItemListener();
		for(int i=0; i<cb.length; i++) {
			cb[i] = new JCheckBox(checkString[i]);
			con.add(cb[i]);
			cb[i].addItemListener(listener);
		}		
		con.add(display);
		con.add(sumLabel);
		setVisible(true);		
	}
	
	class MyItemListener implements ItemListener {
		private int sum = 0;
		public void itemStateChanged(ItemEvent e) {
			JCheckBox item = (JCheckBox) e.getItem();
			int idx = 0;
			String selection;
			
			for(int i=0;i<cb.length; i++) {
				if (item == cb[i]) idx = i;
			}
			
			if(e.getStateChange()==ItemEvent.SELECTED) {
				selection = "선택";
				sum += values[idx];
			}
			else {
				selection = "해제";
				sum -= values[idx];
			}			 
			display.setText(checkString[idx] + "가 " + selection + "되었습니다." );
			sumLabel.setText("합계: "+sum+" 원");
		}
		
	}
	
	public static void main(String[] argv) {
		new CheckItemEvent();
	}

}

```