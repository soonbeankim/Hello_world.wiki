switch에서 str !!
else 는 default 로 


```

package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		
		
//		
//		int result = num1%2;
//		switch(result) {
//		case 0:
//			System.out.println("짝수입니다 ");
//			break;
//		case 1:
//			System.out.println("홀수입니다 ");
//			break;
//		default:
//			break;
//		}
//		
		Scanner scanner = new Scanner(System.in);
		System.out.print("점수를 입력하세요 : ");
		int score = scanner.nextInt();
		
		String str = "";
		
		System.out.println("----------------");
		
		switch (score/10) {
		case 10:
		case 9:
			str = "A";
			break;
		case 8:
			str = "B";
			break;
		case 7:
			str = "C";
			break;
		case 6:
			str = "D";
			break;
		default:
			str = "F";	
			break;
			
		}
		
		System.out.println("당신은 " + str + " 학점 입니다 ");
		
		
//		if (score>=90) {
//			System.out.println("당신은 A학점 입니다 ");
//		} else if (score>=80&&score<90) {
//			System.out.println("당신은 B학점 입니다 ");
//		} else if (score>=70&&score<80) {
//			System.out.println("당신은 C학점 입니다 ");
//		} else if (score>=60&&scor# # # e<70) {
//			System.out.println("당신은 D학점 입니다 ");
//		} else {
//			System.out.println("당신은 학고 F입니다 ");
//		}
	

	}

}


```

