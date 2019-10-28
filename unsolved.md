### while 구글테스트 참고, 클래스 2개로 만들기 


```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		int calcValue = 0; //몫
		int remainder = 0; //나머지
		int sum = 0; // 합
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("Enter an integer(0~9) : ");
		int inPutValue = scanner.nextInt();
		
		//12345%10=5
		//12345/10=1234
		//1234%10=4
		//1234/10=123
		
		calcValue = inPutValue;
		
		while(calcValue!=0) {
			remainder=calcValue%10;
			sum=sum+remainder;
			calcValue = calcValue/10;
			
		}

		System.out.println("Sum of digits :"+ String.format("4%d", sum)+"입니다 ");
	}

}
```


### 숫자 2개 입력, 사칙연산 결과 구하기 

