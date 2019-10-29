### MainClass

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
		
		System.out.print("홀수 or 짝수 (1 or 2) : ");
		int evenOdd = scanner.nextInt();
		
		scanner.close(); //스캐너 안쓸거면 정리해줘야 메모리 낭비가 없음  
		
		System.out.println(">>>>>> Sum Of Result <<<<<<");
		
		IntSum intSum = new IntSum();
		//int result = intSum.fromToIntSum(num1, num2);
		int result = intSum.fromToStepIntSum(num1, num2, evenOdd );
		System.out.println(result);
		
		
		
	}

}


```

### class

```
package com.javalec.base;

public class IntSum {

	//Field IntSum에서 필요한 변수 
	

	
		//Counstructor 생성자 : class이름과 동일하기 쓰기 : 앞글자 쓰고 컨트롤 스페이스 누르면 자동 생성 
		public IntSum() {
			// TODO Auto-generated constructor stub
		}
		
		//Method 기능 :메소드는 수정하지말고, 추가하기!
		
		public int fromToStepIntSum (int i, int j, int k) {
			int resultSum = 0;
			for (int a= i; a<=j; a++) {
				if(k==1&&a%2!=0) {
					resultSum=resultSum+a;
				}else if (k==2&&a%2==0) {
					resultSum=resultSum+a;
				}
				
				
			}
			return resultSum;
		}
		
			
			
			
			
			
			
			
	
}

```