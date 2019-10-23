* https://micropai.tistory.com/48 참고 

```
package com.javaTim.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		
		
//		for (int i = 1; i<=10; i++) {
//			System.out.println(i+"\t"); <------ln떼야함!!!!!!
//			if (i % 2 == 0) {
//				System.out.println("\b");
//			}
//					
//
//		}
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("몇단을 출력할까요? : ");
		int startNumber = scanner.nextInt();
		
		for(int dan= 2; dan<10; dan++) {
		
			System.out.println("\n");
		for(int i = 2; i <=9; i++) {
			
			System.out.println(dan +" X "+ i + " = "+String.format("%2d", dan*i)); //<-----요기
			
			}
		
		
		}
		

	}

}
```