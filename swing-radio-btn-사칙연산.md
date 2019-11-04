### 소수점2자리만!!
굳이 더블투스트링 할 필요 없이 바로 스트링 포맷으로!

```
tfResult.setText(String.format("%7.2f", divNum)); 
```




```
package com.javalec.base;

import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JRadioButton;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;
import javax.swing.SwingConstants;
import javax.swing.ButtonGroup;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import java.awt.event.WindowAdapter;
import java.awt.event.WindowEvent;

public class GUI_02 {

	private JFrame frame;
	private JRadioButton rdbtnAdd;
	private JRadioButton rdbtnSub;
	private JRadioButton rdbtnMul;
	private JRadioButton rdbtnDiv;
	private JTextField tfNum1;
	private JTextField tfNum2;
	private JTextField tfResult;
	private JLabel btnCalc;
	private JLabel label;
	private final ButtonGroup buttonGroup = new ButtonGroup();

	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					GUI_02 window = new GUI_02();
					window.frame.setVisible(true);
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		});
	}

	/**
	 * Create the application.
	 */
	public GUI_02() {
		initialize();
	}

	/**
	 * Initialize the contents of the frame.
	 */
	private void initialize() {
		frame = new JFrame();
		frame.addWindowListener(new WindowAdapter() {
			@Override
			public void windowActivated(WindowEvent e) {
				
				tfNum1.requestFocus(); //action-window activated -숫자1자리에 커서 깜빡이도록!!
				
			}
		});
		frame.setBounds(100, 100, 450, 300);
		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		frame.getContentPane().setLayout(null);
		frame.getContentPane().add(getRdbtnAdd());
		frame.getContentPane().add(getRdbtnSub());
		frame.getContentPane().add(getRdbtnMul());
		frame.getContentPane().add(getRdbtnDiv());
		frame.getContentPane().add(getTfNum1());
		frame.getContentPane().add(getTfNum2());
		frame.getContentPane().add(getTfResult());
		frame.getContentPane().add(getBtnCalc());
		frame.getContentPane().add(getLabel());
		
	}

	private JRadioButton getRdbtnAdd() {
		if (rdbtnAdd == null) {
			rdbtnAdd = new JRadioButton("Add");
			rdbtnAdd.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					
					notYet();
				}
			});
			buttonGroup.add(rdbtnAdd);
			rdbtnAdd.setSelected(true);
			rdbtnAdd.setBounds(16, 22, 88, 23);
		}
		return rdbtnAdd;
	}
	private JRadioButton getRdbtnSub() {
		if (rdbtnSub == null) {
			rdbtnSub = new JRadioButton("Sub");
			rdbtnSub.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					//- 버
					notYet();
					
				}
			});
			buttonGroup.add(rdbtnSub);
			rdbtnSub.setBounds(116, 22, 88, 23);
		}
		return rdbtnSub;
	}
	private JRadioButton getRdbtnMul() {
		if (rdbtnMul == null) {
			rdbtnMul = new JRadioButton("Mul");
			rdbtnMul.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					
					notYet();
				}
			});
			buttonGroup.add(rdbtnMul);
			rdbtnMul.setBounds(216, 22, 88, 23);
		}
		return rdbtnMul;
	}
	private JRadioButton getRdbtnDiv() {
		if (rdbtnDiv == null) {
			rdbtnDiv = new JRadioButton("Div");
			rdbtnDiv.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					notYet();
					
				}
			});
			buttonGroup.add(rdbtnDiv);
			rdbtnDiv.setBounds(319, 22, 88, 23);
		}
		return rdbtnDiv;
	}
	private JTextField getTfNum1() {
		if (tfNum1 == null) {
			tfNum1 = new JTextField();
			tfNum1.setHorizontalAlignment(SwingConstants.TRAILING);
			tfNum1.setBounds(16, 92, 110, 26);
			tfNum1.setColumns(10);
		}
		return tfNum1;
	}
	private JTextField getTfNum2() {
		if (tfNum2 == null) {
			tfNum2 = new JTextField();
			tfNum2.setHorizontalAlignment(SwingConstants.TRAILING);
			tfNum2.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					
					//tfNum2에 엔터
					
					notYet();
					
				}
			});
			tfNum2.setColumns(10);
			tfNum2.setBounds(168, 92, 110, 26);
		}
		return tfNum2;
	}
	private JTextField getTfResult() {
		if (tfResult == null) {
			tfResult = new JTextField();
			tfResult.setHorizontalAlignment(SwingConstants.TRAILING);
			tfResult.setColumns(10);
			tfResult.setBounds(319, 92, 110, 26);
		}
		return tfResult;
	}
	private JLabel getBtnCalc() {
		if (btnCalc == null) {
			btnCalc = new JLabel("");
			btnCalc.setHorizontalAlignment(SwingConstants.CENTER);
			btnCalc.setBounds(128, 89, 40, 33);
		}
		return btnCalc;
	}
	private JLabel getLabel() {
		if (label == null) {
			label = new JLabel("=");
			label.setHorizontalAlignment(SwingConstants.CENTER);
			label.setBounds(279, 89, 40, 33);
		}
		return label;
	}
	
	
		private void notYet() { // 두번째 숫자 엔터로 활성화 + 라디오버튼 클릭으로 활성화 시키기 
		
			
			int fNumCheck =tfNum1.getText().trim().length(); 
			int sNumCheck =tfNum2.getText().trim().length(); 
			
			if(fNumCheck ==0||sNumCheck==0) { //위순서가 매우 중요 포인트임!!!!!
				JOptionPane.showMessageDialog(null, " 숫자를 입력하세요 ");
			}else {
			
			int fNum=Integer.parseInt(tfNum1.getText()); //글자 가져오기+숫자로 바꿔주기 
			int sNum=Integer.parseInt(tfNum2.getText());
			
			int addNum= fNum+sNum ;
			int subNum = fNum-sNum;
			int mulNum = fNum*sNum;
			double divNum = (double)fNum/sNum; //앞뒤로 더블주기 
			  
				  
			
				if(rdbtnAdd.isSelected()==true) {
					tfResult.setText(Integer.toString(addNum));
					btnCalc.setText("+");
				}
				if(rdbtnSub.isSelected()==true) {
					tfResult.setText(Integer.toString(subNum));
					btnCalc.setText("-");
				}
				if(rdbtnMul.isSelected()==true) {
					tfResult.setText(Integer.toString(mulNum));
					btnCalc.setText("X");
				}
				if(rdbtnDiv.isSelected()==true) {				
					
					tfResult.setText(Double.toString(divNum)); //"더블"투스트링!!
					btnCalc.setText("/");
				}
			  }
		}
	
	
	
	
	
}//----------


```