### Main Class

```
package com.javaTim.base;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
		Account bobsAccount = new Account("12345", 0.00,"Bob Brown","myemail@gmail.com",
				"(02)123-4567");
//		bobsAccount.setNumber("1234");
//		bobsAccount.setBalance(0.00);
//		bobsAccount.setCustomerEmailAddress("binybing@gmail.com");
//		bobsAccount.setCustomerName("biny");
//		bobsAccount.withdrawl(100.0);
		System.out.println(bobsAccount.getCustomerEmailAddress());
		System.out.println(bobsAccount.getCustomerName());
		bobsAccount.deposit(50.0);
		bobsAccount.withdrawl(100.0);
		
		bobsAccount.deposit(51.0);
		bobsAccount.withdrawl(100.0);
		
	}

}package com.javaTim.base;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
		Account bobsAccount = new Account("12345", 0.00,"Bob Brown","myemail@gmail.com",
				"(02)123-4567");
//		bobsAccount.setNumber("1234");
//		bobsAccount.setBalance(0.00);
//		bobsAccount.setCustomerEmailAddress("binybing@gmail.com");
//		bobsAccount.setCustomerName("biny");
//		bobsAccount.withdrawl(100.0);
		System.out.println(bobsAccount.getCustomerEmailAddress());
		System.out.println(bobsAccount.getCustomerName());
		bobsAccount.deposit(50.0);
		bobsAccount.withdrawl(100.0);
		
		bobsAccount.deposit(51.0);
		bobsAccount.withdrawl(100.0);
		
	}

}

```

### Account Class
아래처럼 설정해 두면, 
```
public Account(String number, double balance, String customerName, 
			String customerEmailAddress, String customerPhoneNumber) {
		this.customerPhoneNumber=number;
		this.balance=balance;
		this.customerName=customerName;
		this.customerEmailAddress=customerEmailAddress;
		
	}
```
메인클래스에서는 // 내용 삭제하고, ( ) 안의 내용으로 입력 가능 
```
Account bobsAccount = new Account("12345", 0.00,"Bob Brown","myemail@gmail.com",
				"(02)123-4567");
//		bobsAccount.setNumber("1234");
//		bobsAccount.setBalance(0.00);
//		bobsAccount.setCustomerEmailAddress("binybing@gmail.com");
//		bobsAccount.setCustomerName("biny");
//		bobsAccount.withdrawl(100.0);

```



```
package com.javaTim.base;

public class Account {

	//Fields
	private String number;
	private double balance;
	private String customerName;
	private String customerEmailAddress;
	private String customerPhoneNumber;
	
	
	public void deposit(double depositAmount) {
		this.balance += depositAmount;
		System.out.println("Deposit of "+ depositAmount +"made. New balance is "+this.balance );
	}
	
	public void withdrawl(double withdrawalAmount) {
		if(balance-withdrawalAmount <=0) {
			System.out.println("Only "+balance+" available ");
		} else {
			balance-=withdrawalAmount;
			System.out.println("withdrawal of "+withdrawalAmount 
					+ " processed. Remaining balance = "+balance);
		}
	}

	public Account(String number, double balance, String customerName, 
			String customerEmailAddress, String customerPhoneNumber) {
		this.customerPhoneNumber=number;
		this.balance=balance;
		this.customerName=customerName;
		this.customerEmailAddress=customerEmailAddress;
		
	} //이렇게 하면, main에서 간단하게 바꿀 수 있음 
	
	//field 데이터 - source - getter and setter로 자동 완
	public String getNumber() {
		return number;
	}
	public void setNumber(String number) {
		this.number = number;
	}
	public double getBalance() {
		return balance;
	}
	public void setBalance(double balance) {
		this.balance = balance;
	}
	public String getCustomerName() {
		return customerName;
	}
	public void setCustomerName(String customerName) {
		this.customerName = customerName;
	}
	public String getCustomerEmailAddress() {
		return customerEmailAddress;
	}
	public void setCustomerEmailAddress(String customerEmailAddress) {
		this.customerEmailAddress = customerEmailAddress;
	}
	public String getCustomerPhoneNumber() {
		return customerPhoneNumber;
	}
	public void setCustomerPhoneNumber(String customerPhoneNumber) {
		this.customerPhoneNumber = customerPhoneNumber;
	}
	
	
	
	
	
	
}


```