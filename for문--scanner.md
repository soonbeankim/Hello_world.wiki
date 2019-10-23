```

package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) { // 만약 없으면, main 컨트롤 스페이스 치면 만들어줌 
	
		
	//강의 기	본 
//	int tot = 0;
//	
//	for(int i = 1; i<=10; i++) {
//		tot = tot + i;
//		}
//		System.out.println(tot);

		
		//1~1000까지 홀수끼리, 짝수끼리 
//		int sum1 = 0;
//		int sum2 = 0;
//		for(int i=1; i<=1000; i++) {
//			if (i%2==1) { //홀수 i, 짝수 i끼리 합 
//				sum1=sum1+i;
//			} else {
//				sum2=sum2+i;
//			}
//			
//
//		}
//		System.out.println(sum1);
//		System.out.println(sum2);
		

		
		//시작1,끝1000, 3배수 합 
		
//		Scanner scanner = new Scanner(System.in);
//		System.out.print("시작 범위는? : ");
//		int start = scanner.nextInt();
//		
//		System.out.print("끝 범위는? : ");
//		int end = scanner.nextInt();
//		
//		System.out.print("숫자는? : ");
//		int num = scanner.nextInt();
//		
//		int sum = 0;
//		for (int i = start; i<=end; i++) {
//			if (i%num==0) {
//				sum = sum+i;
//				
//			}
//		}
//		
//		System.out.println(sum);
		
		//구구단 만들기 
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("구구단 시작  : ");
		int startNumber = scanner.nextInt();
		
		System.out.print("구구단 끝 : ");
		int endNumber = scanner.nextInt();
		
	
		for( int dan = startNumber; dan <= endNumber; dan++) {
			System.out.println(dan+"단 ");
			
			for( int i = 1; i <= 9; i++) {
				
				if(i%2==0) {
					
					System.out.println(dan+"X "+i+" ="+dan*i);
					
				}else {
					System.out.println(dan+"X * "+"="+dan*i);
				}
				
				
				
				
			}
				
		}
			
	}
	
}

```