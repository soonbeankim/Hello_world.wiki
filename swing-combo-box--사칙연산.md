### div 소숫점 2자리

```
tfResult.setText(String.format("%7.2f", divNum)); 
				//스트링포맷이 스트링이니까 굳이 더블투스트링 안해도 ok
```

```
package com.javalec.base;

import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JComboBox;
import javax.swing.DefaultComboBoxModel;
import javax.swing.JTextField;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.SwingConstants;
import java.awt.event.WindowAdapter;
import java.awt.event.WindowEvent;

public class MainClass {

	private JFrame frame;
	private JComboBox comboCalc;
	private JTextField tfNum1;
	private JLabel lblName;
	private JTextField tfNum2;
	private JLabel lblName_1;
	private JTextField tfResult;
	private JLabel lblResult;

	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					MainClass window = new MainClass();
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
	public MainClass() {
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
				
				tfNum1.requestFocus(); //tfNum1	에 커서 깜빡이 시작!!!! 
				
			}
		});
		frame.setBounds(100, 100, 450, 300);
		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		frame.getContentPane().setLayout(null);
		frame.getContentPane().add(getComboCalc());
		frame.getContentPane().add(getTfNum1());
		frame.getContentPane().add(getLblName());
		frame.getContentPane().add(getTfNum2());
		frame.getContentPane().add(getLblName_1());
		frame.getContentPane().add(getTfResult());
		frame.getContentPane().add(getLblResult());
	}
	private JComboBox getComboCalc() {
		if (comboCalc == null) {
			comboCalc = new JComboBox();
			comboCalc.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					//comboFruit 
					
					/*
					 * String strFruit = comboFruit.getSelcetedItem().toString90;
					 * tfFruit.setText(strFruit);
					 */
					
					calcAction();
					
					
					
					
					
					
				}
			});
			comboCalc.setModel(new DefaultComboBoxModel(new String[] {"Add", "Sub", "Mul", "Div"}));
			comboCalc.setBounds(18, 17, 126, 27);
		}
		return comboCalc;
	}
	
	
	
	
	
	
	
	
	
	private JTextField getTfNum1() {
		if (tfNum1 == null) {
			tfNum1 = new JTextField();
			tfNum1.setHorizontalAlignment(SwingConstants.TRAILING);
			tfNum1.setBounds(96, 56, 130, 26);
			tfNum1.setColumns(10);
		}
		return tfNum1;
	}
	private JLabel getLblName() {
		if (lblName == null) {
			lblName = new JLabel("Num1");
			lblName.setBounds(28, 61, 61, 16);
		}
		return lblName;
	}
	private JTextField getTfNum2() {
		if (tfNum2 == null) {
			tfNum2 = new JTextField();
			tfNum2.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					
					calcAction();
				}
			});
			tfNum2.setHorizontalAlignment(SwingConstants.TRAILING);
			tfNum2.setColumns(10);
			tfNum2.setBounds(96, 94, 130, 26);
		}
		return tfNum2;
	}
	private JLabel getLblName_1() {
		if (lblName_1 == null) {
			lblName_1 = new JLabel("Num2");
			lblName_1.setBounds(28, 99, 61, 16);
		}
		return lblName_1;
	}
	private JTextField getTfResult() {
		if (tfResult == null) {
			tfResult = new JTextField();
			tfResult.setHorizontalAlignment(SwingConstants.TRAILING);
			tfResult.setEditable(false);
			tfResult.setColumns(10);
			tfResult.setBounds(96, 132, 130, 26);
		}
		return tfResult;
	}
	private JLabel getLblResult() {
		if (lblResult == null) {
			lblResult = new JLabel("Result");
			lblResult.setBounds(28, 137, 61, 16);
		}
		return lblResult;
	}
	
	
	private void calcAction() {
		
		int fNumCheck = tfNum1.getText().trim().length();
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
			
			String strCalc = comboCalc.getSelectedItem().toString();
			//tfResult.setText(strCalc);
			if(strCalc=="Add") {
				tfResult.setText(Integer.toString(addNum));
			}
			if(strCalc=="Sub") {
				tfResult.setText(Integer.toString(subNum));
			}
			if(strCalc=="Mul") {
				tfResult.setText(Integer.toString(mulNum));
			}
			if(strCalc=="Div") {
				tfResult.setText(Double.toString(divNum));
			}
			

			
			
		}
		
	}
	
	
}//------------


```