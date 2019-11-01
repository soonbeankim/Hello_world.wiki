### 메인클래스
```
package com.javalec.base;

public class MainClass {

	public static void main(String[] args) {
package com.javalec.base;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		FirstSon firstSon = new FirstSon();
		SecondSon secondSon = new SecondSon();
		
		secondSon.takeChoco();
		firstSon.takeChoco();
		
		
		

	}

}
		// TODO Auto-generated method stub
		
		FirstSon firstSon = new FirstSon();
		SecondSon secondSon = new SecondSon();
		
		secondSon.takeChoco();
		firstSon.takeChoco();
		
		
		

	}

}


```

### 마마백클래스
초코에 스태틱 주기
```
package com.javalec.base;
//엄마가방에 초코는 하나인데, 아들 둘다 먹고파  

public class MamaBag {

	public static int choco = 1; 
	//static을 쓰면 변수가 이탤릭체로 바뀜:공통변수로 쓰겠다!! 
	
	
	public MamaBag() {
		// TODO Auto-generated constructor stub
	}
	
	
	
	
	
}


```
### 첫째아들 클래스=둘째아들 클래스 
뉴 마마백으로 부르지 않기
```
package com.javalec.base;

public class FirstSon {

	public FirstSon() {
		// TODO Auto-generated constructor stub
	}
	
	public void takeChoco() {
		//MamaBag bag = new MamaBag(); 
		//bag.choco=bag.choco-1;
		
		MamaBag.choco= MamaBag.choco-1; 
		// choco를 static주었기 때문에,, 
		if(MamaBag.choco<0){
			System.out.println("첫째는 초코파이가 먹고싶어요 ");
		}else {
			System.out.println("첫째는 맛있게 먹었어요 ");
		}
	}
	
	
}


```

