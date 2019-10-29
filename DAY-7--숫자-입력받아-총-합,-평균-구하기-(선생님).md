### 메인클래스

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
		
		scanner.close(); //스캐너 안쓸거면 정리해줘야 메모리 낭비가 없음  
		
		System.out.println(">>>>>> Sum Of Result <<<<<<");
		
		IntSum intSum = new IntSum();
		int result = intSum.fromToIntSum(num1, num2);
		System.out.println(result);
		
		
		
	}

}
```

### Sum Class

```
package com.javalec.base;


/*
 * Function
 * 2개의 정수를 입력받아 1씩 증가하면서 from~ to 숫자의 합을 구하기 
 */
public class IntSum {

	//Field IntSum에서 필요한 변
	
	
	
	
	//Counstructor 생성자 : class이름과 동일하기 쓰기 : 앞글자 쓰고 컨트롤 스페이스 누르면 자동 생성 
	public IntSum() {
		// TODO Auto-generated constructor stub
	}
	
	
	
	
	
	//Method 기능 
	public int fromToIntSum(int i, int j){
		int resultSum = 0;
		for (int k=i; k<=j; k++) {
			resultSum = resultSum+k;
			
		}
		return resultSum;
	}
	
	
	
	
}

```