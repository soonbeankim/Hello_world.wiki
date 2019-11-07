### 데이터 이름~관계 입력받아 저장하기
```
	PreparedStatement ps = null;
		try {
			Class.forName("com.mysql.cj.jdbc.Driver");
			Connection conn_mysql = DriverManager.getConnection(url_mysql, id_mysql, pw_mysql);
			Statement stmt_mysql = conn_mysql.createStatement();
			
			String A = "insert into userinfo(name,telno,address,email,relation) ";
			String B = "values(?,?,?,?,?)"; //---쪼 위에 prepared Statement가 해결해줄것
			
			ps=conn_mysql.prepareStatement(A+B);
			ps.setString(1,tfName.getText().trim());
			ps.setString(2,tfTel.getText().trim());
		PreparedStatement ps = null;
		try {
			Class.forName("com.mysql.cj.jdbc.Driver");
			Connection conn_mysql = DriverManager.getConnection(url_mysql, id_mysql, pw_mysql);
			Statement stmt_mysql = conn_mysql.createStatement();
			
			String A = "insert into userinfo(name,telno,address,email,relation) ";
			String B = "values(?,?,?,?,?)"; //---쪼 위에 prepared Statement가 해결해줄것
			
			ps=conn_mysql.prepareStatement(A+B);
			ps.setString(1,tfName.getText().trim());
			ps.setString(2,tfTel.getText().trim());
			ps.setString(3,tfAddress.getText().trim());
			ps.setString(4,tfEmail.getText().trim());
			ps.setString(5,tfRelation.getText().trim());
			//젤 처음에 있는 tfName을 여기다 넣어줘라~
			ps.executeUpdate();
			
			conn_mysql.close();
			
			JOptionPane.showMessageDialog(null, tfName.getText()+"님의 정보가 입력되었습니다 ");
			
		}catch(Exception e){
			JOptionPane.showMessageDialog(null, "오류가 발생했습니다. 연락주세요! ");
			e.printStackTrace();
		}
			ps.setString(3,tfAddress.getText().trim());
			ps.setString(4,tfEmail.getText().trim());
			ps.setString(5,tfRelation.getText().trim());
			//젤 처음에 있는 tfName을 여기다 넣어줘라~
			ps.executeUpdate();
			
			conn_mysql.close();
			
			JOptionPane.showMessageDialog(null, tfName.getText()+"님의 정보가 입력되었습니다 ");
			
		}catch(Exception e){
			JOptionPane.showMessageDialog(null, "오류가 발생했습니다. 연락주세요! ");
			e.printStackTrace();
		}
	

```





```

package com.javalec.base;

import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;
import javax.swing.JButton;
import java.awt.event.ActionListener;
import java.sql.Connection;
import java.sql.DriverManager;
//import java.sql.Driver;
import java.sql.PreparedStatement;
import java.sql.Statement;
import java.awt.event.ActionEvent;

public class Userinsert {

	private JFrame frame;
	private JLabel lblNewLabel;
	private JTextField tfName;
	private JLabel label;
	private JTextField tfTel;
	private JLabel label_1;
	private JTextField tfAddress;
	private JLabel label_2;
	private JTextField tfEmail;
	private JLabel label_3;
	private JTextField tfRelation;
	private JButton btnInsert;

	//데이터베이스 환경 정의
	private final String url_mysql = "jdbc:mysql://127.0.0.1/useraddress?serverTimezone=UTC&characterEncoding=utf8&useSSL=FALSE";
	private final String id_mysql = "root";
	private final String pw_mysql ="qwer1234";
	//-------------------
	
	
	
	
	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					Userinsert window = new Userinsert();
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
	public Userinsert() {
		initialize();
	}

	/**
	 * Initialize the contents of the frame.
	 */
	private void initialize() {
		frame = new JFrame();
		frame.setTitle("주소록 입력");
		frame.setBounds(100, 100, 450, 300);
		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		frame.getContentPane().setLayout(null);
		frame.getContentPane().add(getLblNewLabel());
		frame.getContentPane().add(getTfName());
		frame.getContentPane().add(getLabel());
		frame.getContentPane().add(getTfTel());
		frame.getContentPane().add(getLabel_1());
		frame.getContentPane().add(getTfAddress());
		frame.getContentPane().add(getLabel_2());
		frame.getContentPane().add(getTfEmail());
		frame.getContentPane().add(getLabel_3());
		frame.getContentPane().add(getTfRelation());
		frame.getContentPane().add(getBtnInsert());
	}
	private JLabel getLblNewLabel() {
		if (lblNewLabel == null) {
			lblNewLabel = new JLabel("성명 ");
			lblNewLabel.setBounds(31, 32, 61, 16);
		}
		return lblNewLabel;
	}
	private JTextField getTfName() {
		if (tfName == null) {
			tfName = new JTextField();
			tfName.setBounds(87, 27, 130, 26);
			tfName.setColumns(10);
		}
		return tfName;
	}
	private JLabel getLabel() {
		if (label == null) {
			label = new JLabel("전화번호");
			label.setBounds(31, 65, 61, 16);
		}
		return label;
	}
	private JTextField getTfTel() {
		if (tfTel == null) {
			tfTel = new JTextField();
			tfTel.setColumns(10);
			tfTel.setBounds(87, 60, 130, 26);
		}
		return tfTel;
	}
	private JLabel getLabel_1() {
		if (label_1 == null) {
			label_1 = new JLabel("주소");
			label_1.setBounds(31, 103, 61, 16);
		}
		return label_1;
	}
	private JTextField getTfAddress() {
		if (tfAddress == null) {
			tfAddress = new JTextField();
			tfAddress.setColumns(10);
			tfAddress.setBounds(87, 98, 295, 26);
		}
		return tfAddress;
	}
	private JLabel getLabel_2() {
		if (label_2 == null) {
			label_2 = new JLabel("전자우편");
			label_2.setBounds(31, 141, 61, 16);
		}
		return label_2;
	}
	private JTextField getTfEmail() {
		if (tfEmail == null) {
			tfEmail = new JTextField();
			tfEmail.setColumns(10);
			tfEmail.setBounds(87, 136, 295, 26);
		}
		return tfEmail;
	}
	private JLabel getLabel_3() {
		if (label_3 == null) {
			label_3 = new JLabel("관계");
			label_3.setBounds(31, 179, 61, 16);
		}
		return label_3;
	}
	private JTextField getTfRelation() {
		if (tfRelation == null) {
			tfRelation = new JTextField();
			tfRelation.setColumns(10);
			tfRelation.setBounds(87, 174, 295, 26);
		}
		return tfRelation;
	}
	private JButton getBtnInsert() {
		if (btnInsert == null) {
			btnInsert = new JButton("입력");
			btnInsert.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					
					//입력버튼 액
					InsertAction();
					
					
				}
			});
			btnInsert.setBounds(252, 27, 117, 54);
		}
		return btnInsert;
	}
	
	private void InsertAction() {
		
		PreparedStatement ps = null;
		try {
			Class.forName("com.mysql.cj.jdbc.Driver");
			Connection conn_mysql = DriverManager.getConnection(url_mysql, id_mysql, pw_mysql);
			Statement stmt_mysql = conn_mysql.createStatement();
			
			String A = "insert into userinfo(name) ";
			String B = "values(?)"; //---쪼 위에 prepared Statement가 해결해줄것
			
			ps=conn_mysql.prepareStatement(A+B);
			ps.setString(1,tfName.getText().trim());
			//젤 처음에 있는 tfName을 여기다 넣어줘라~
			ps.executeUpdate();
			
			conn_mysql.close();
			
			JOptionPane.showMessageDialog(null, tfName.getText()+"님의 정보가 입력되었습니다 ");
			
		}catch(Exception e){
			JOptionPane.showMessageDialog(null, "오류가 발생했습니다. 연락주세요! ");
			e.printStackTrace();
		}
		
	}
	
	
	
	
	
	
	
	
}//----------------------


```