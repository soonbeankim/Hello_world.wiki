### Main Class

```
package com.javalec.base; //교재 186쪽부터 

public class MainClass {

	public static void main(String[] args) {
		//메인 메서드는 for, if, []이런거 없이 한눈에 볼 수 있도록 만들기 
		
		int num1= 10;
		int num2= 100;
		
		Sum seo = new Sum();
		int sum= seo.sumCalc(num1, num2);
		
		EvenOdd seo1 = new EvenOdd();
		String chk = seo1.evenOddCal(sum);
		
		
		
//		SumEvenOdd seo = new SumEvenOdd();
		
//		
//		int sum = seo.sumCalc(num1, num2);//합계 
//		String chk = seo.evenOdd(sum);
		System.out.println(num1 + "~" +num2+ "합 : "+ sum );
		System.out.println(chk + " 입니다 ");
		
		
		
	}

}


```

### Sum class

```
package com.javalec.base;

public class Sum {
//field-constructor-method순으로 
	
	//field
	int hap = 0;
	
	//constructor
	public Sum() {
		
	}
	//class constructor 이름은 같고 나머지는 다르게 / 대문자로 시작 
	
	//method 는 소문자로 시작 
	
	public int sumCalc(int i, int j) {
		int sum = 0;
		for(int ii = i; ii <= j; ii++) {
			sum+=ii; // sum = sum+ii 
		}
		int hap=sum;
		System.out.println(sum);
		return hap; 
		
	}
}

```

### EvenOdd Class

```
package com.javalec.base;

public class Sum {
//field-constructor-method순으로 
	
	//field
	int hap = 0;
	
	//constructor
	public Sum() {
		
	}
	//class constructor 이름은 같고 나머지는 다르게 / 대문자로 시작 
	
	//method 는 소문자로 시작 
	
	public int sumCalc(int i, int j) {
		int sum = 0;
		for(int ii = i; ii <= j; ii++) {
			sum+=ii; // sum = sum+ii 
		}
		int hap=sum;
		System.out.println(sum);
		return hap; 
		
	}
}
```

### sumEvenOdd 처음 설명
```
package com.javalec.base;

public class SumEvenOdd {
	//같은 패키지 안의 내용은 같이 쓸 수 있음 
	
//		//Fields :내가 필요한 변수 
		int hap = 0;
//		

//		//Constructor :생성자 , 클라스 이름과 같게
//		public SumEvenOdd() {
//			// SumEvenOdd seo = new SumEvenOdd () 라고 써 줘야 다른데서 이걸 쓸 수 있음 
//			// seo는 내가 사용할 변수 이름 
//		}
//			
//		//Method : . 하면 뒤에 보이는 내용들 public 공개할것, private 비공개
//		public int sumCalc(int i, int j) {
//			int sum = 0;
//			for(int ii = i; ii <= j; ii++) {
//				sum+=ii; // sum = sum+ii 
//			}
//			int hap=sum;
//			System.out.println(sum); 
//			
//		}
//		
		public String evenOdd() {
			int k = hap%2;
			String chk = "";
		
			if(k==0) {
				chk = "짝수 ";
		
			}else {
				chk = "홀수";
				
			}System.out.println(chk );
			return chk; 
		
		
	
}
	
	

}


```