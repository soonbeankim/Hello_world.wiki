### 메인

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);
		
		System.out.print("첫번째 숫자를 입력하세요 : ");
		int num1 = scanner.nextInt();
		
		System.out.print("번째 숫자를 입력하세요 : ");
		int num2 = scanner.nextInt();
		
		
		Result result = new Result();
		result.resultP(num1, num2);
		
		//Result resultM = new Result(); 생략해도 잘 돌아감 
		result.resultM(num1, num2);
		
		//Result resultMul = new Result();
		result.resultMul(num1, num2);
		
		//Result resultD = new Result();
		result.resultD(num1, num2);
		
		

	}

}

```




### 클래스

```
package com.javalec.base;

public class Result {
	//f

	//c
	public Result () {
		
	}
	
	//m
	
	public void resultP(int num1, int num2) {
		// TODO Auto-generated method stub
		System.out.println(num1 +num2);
//		System.out.println(num1 -num2);
//		System.out.println(num1 *num2);
//		System.out.println((double)num1 /num2);
		
	}
	public void resultM(int num1, int num2) {
		System.out.println(num1 - num2);
	}
	
	public void resultMul(int num1, int num2) {
		System.out.println(num1 * num2);
	}
	
	public void resultD(int num1, int num2) {
		System.out.println((double)num1 / num2);
	}
	//public void resultD(double num1, double num2) {
	//	System.out.println(num1 / num2);
	//}
	//아예 더블로 받고 시작
	
	
	
	
}


```