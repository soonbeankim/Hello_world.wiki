### ㅇㅔ러
```

package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("첫번째 숫자를 입력하세요 : ");
		int num1 = scanner.nextInt();
		
		System.out.print("두번째 숫자를 입력하세요 : ");
		int num2 = scanner.nextInt();
		
		while(true) {
		System.out.print("1.덧셈 2.뺄셈 3.곱셈 4.나눗셈 5.종료 ==>");
		int choice = scanner.nextInt();
		int [] choiceArray = new int[10];
		
		
		for(int k = choiceArray.length; k>=0; k--) {
			choiceArray[k]=choice%10;
			choice = choice/10;
			
		}
		
		for(int i = choiceArray.length; i>=0; i--) {
		
		if ([i] ==1) {
			AddSum addsum = new AddSum ();
			int result = addsum.addSum(num1, num2);
			System.out.println("덧셈의 결과는 "+ result+" 입니다. ");
			
		}else if (a[i]==2) {
			MinusCalc minusCalc = new MinusCalc();
			int result = minusCalc.minusCalc(num1, num2);
			System.out.println("뺄셈의 결과는 "+ result+ " 입니다. ");
		}else if (a[i] ==3) {
			IntMul mul = new IntMul();
			int result = mul.mulCalc(num1, num2);
			System.out.println("곱셈의 결과는 "+ result+" 입니다.");
		}else if (a ==4) {
			Div div = new Div();
			double result = div.div(num1, num2);
					System.out.println("나누기의 결과는 "+result +"입니다. ");
			
		}else {
			System.out.println("감사합니다. ");
			break; //키포인트 
		}
		}
		}
	}
}



```

### 사칙연산 값을 123으로 지정하고 (성공, 근데 5 해도 끝나지가 않음...)

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("첫번째 숫자를 입력하세요 : ");
		int num1 = scanner.nextInt();
		
		System.out.print("두번째 숫자를 입력하세요 : ");
		int num2 = scanner.nextInt();
		
		while(true) {
		System.out.print("1.덧셈 2.뺄셈 3.곱셈 4.나눗셈 5.종료 ==>");
		int choice = scanner.nextInt();
		int [] choiceArray = new int[10];
		
		
		for(int k = 2; k>=0; k--) {
			choiceArray[k]=choice%10;
			choice = choice/10;
			
		}
		
		for(int i = 0; i<3; i++) {
		
		if (choiceArray[i] ==1) {
			AddSum addsum = new AddSum ();
			int result = addsum.addSum(num1, num2);
			System.out.println("덧셈의 결과는 "+ result+" 입니다. ");
			
		}else if (choiceArray[i]==2) {
			MinusCalc minusCalc = new MinusCalc();
			int result = minusCalc.minusCalc(num1, num2);
			System.out.println("뺄셈의 결과는 "+ result+ " 입니다. ");
		}else if (choiceArray[i] ==3) {
			IntMul mul = new IntMul();
			int result = mul.mulCalc(num1, num2);
			System.out.println("곱셈의 결과는 "+ result+" 입니다.");
		}else if (choiceArray[i] ==4) {
			Div div = new Div();
			double result = div.div(num1, num2);
					System.out.println("나누기의 결과는 "+result +"입니다. ");
			
		}else {
			System.out.println("감사합니다. ");
			break; //키포인트 
		}
		}
		}
	}
}


```