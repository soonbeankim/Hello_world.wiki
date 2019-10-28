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