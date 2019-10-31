### MainClass

```
package com.javalec.base;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		//Instance생성
		DmbCellPhone dmbCellPhone = new DmbCellPhone("자바폰", "검정", 10);
		
		//상속받은 필드 출력
		System.out.println(">>>>>부모필드<<<<<");
		System.out.println("모델 : "+dmbCellPhone.model1);
		System.out.println("색상 : "+dmbCellPhone.color);
		System.out.println("----------------------------");
		
		//자체필드 출력
		System.out.println(">>>>>자식필드<<<<<");
		System.out.println("채널 : "+dmbCellPhone.channel);
		
		//상속받은 Method 호출
		System.out.println(">>>>>부모Method<<<<<");
		dmbCellPhone.powerOn();
		dmbCellPhone.bell();
		dmbCellPhone.sendVoice ("여보세요? ");
		dmbCellPhone.receiveVoice ("안녕하세요! 저는 홍길동 인데요 ");
		dmbCellPhone.sendVoice("아! 반갑습니다. 그럼 안녕히~~~");
		System.out.println("---------------------------------");
		
		//자체 Method호출
		System.out.println(">>>>>자식Method<<<<<");
		dmbCellPhone.turnDmb();
		dmbCellPhone.changeChannelDmb(12);
		dmbCellPhone.turnOffDmb();
		System.out.println("----------------------------------");
	}

}


```

### parents class
```
package com.javalec.base;

public class Phone {
	//Field
	public String model;
	public String color;
	
	
	
	//Constructor
	public Phone() {
		// TODO Auto-generated constructor stub
	}
	
	
	//Method
	public void powerOn() {
		System.out.println("전원을 켭니다 ");
	}
	public void powerOff() {
		System.out.println("전원을 끕니다 ");
	}
	public void bell() {
		System.out.println("벨이 울립니다 ");
	}
	public void sendVoice(String message) {
		System.out.println("본인 : "+ message);
	}
	public void receiveVoice(String message) {
		System.out.println("상대방 : "+message);
	}
	public void hangUp() {
		System.out.println("전화를 끊습니다 ");
	}
	
}

```

### Child Class

```
package com.javalec.base;

public class DmbCellPhone extends Phone {

	//Field
	public String model1 ;
	public String color ;
	public int channel ;
	

	
	//Constructor
	public DmbCellPhone(String model1, String color, int channel) {
		super();
		this.model1 = model1;
		this.color = color;
		this.channel = channel;
	}
	
	
	
	
	
//	public DmbCellPhone(String model, String Color, int channel) {
//		super();
//		this.channel = channel;
//	}

	
	//Method

	public void model1() {
		
	}

	public void turnDmb() {
		System.out.println("채널 "+channel+" 번 DMB방송 수신을 시작합니다  ");
	}
	public void changeChannelDmb (int i) {
		System.out.println("채널 "+i+" 번 으로 바꿉니다  ");
	}
	
	public void turnOffDmb() {
		System.out.println("DMB 방송 수신을 멈춥니다 ");
	}
	
	
}


```
