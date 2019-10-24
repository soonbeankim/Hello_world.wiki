```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {
	public static void main(String[] args) {
		
//		Scanner scanner = new Scanner(System.in);//Scanner 치고 컨트롤 스페이스 
//		System.out.print("점수를 입력하세요 : ");
//		int score = scanner.nextInt();
//		
//		System.out.println("----------------");
//		
//		if (score>=90) {
//			System.out.println("당신은 A학점 입니다 ");
//		} else if (score>=80&&score<90) {
//			System.out.println("당신은 B학점 입니다 ");
//		} else if (score>=70&&score<80) {
//			System.out.println("당신은 C학점 입니다 ");
//		} else if (score>=60&&score<70) {
//			System.out.println("당신은 D학점 입니다 ");
//		} else {
//			System.out.println("당신은 학고 F입니다 ");
//		}
		
		
//		Scanner scanner = new Scanner(System.in);//Scanner 치고 컨트롤 스페이스 
//		//입력
//		System.out.print("점수를 입력하세요 : ");
//		int score = scanner.nextInt();
//		
//		String grade = "";
//		System.out.println("----------------");
//		//처리
//		if (score>=90) {
//			grade = "A";
//		} else if (score>=80&&score<90) {
//			grade = "B";
//		} else if (score>=70&&score<80) {
//			grade = "C";
//		} else if (score>=60&&score<70) {
//			grade = "D";
//		} else {
//			grade = "F";
//		}
//		//출력
//		System.out.println("당신은 " + grade + " 학점 입니다 ");
		
		Scanner scanner = new Scanner(System.in);//Scanner 치고 컨트롤 스페이스 
		//입력
		System.out.print("영어 점수를 입력하세요 : ");
		int englishScore = scanner.nextInt();
		
		System.out.print("국어 점수를 입력하세요 : ");
		int koreanScore = scanner.nextInt();
		
		System.out.print("수학 점수를 입력하세요 : ");
		int mathScore = scanner.nextInt();
		
		System.out.println("----------------");
		
		double averageScore = (englishScore+koreanScore+mathScore)/3;
	
		System.out.println("평균 점수는 "+ averageScore +"입니다 ");
		//처리
		//영
		String grade = "";
		if ( englishScore > averageScore ) {
			grade = "보다 높습니다 ";
		} else if (englishScore == averageScore) {
			grade = "입니다 ";
		} else {
			grade = "보다 낮습니다 ";
		}
		 
		String grade2 ="";
		if ( koreanScore > averageScore ) {
			grade2 = "보다 높습니다 ";
		} else if (koreanScore == averageScore) {
			grade2 = "입니다 ";
		} else {
			grade2 = "보다 낮습니다 ";
		}
		
		String grade3 ="";
		if ( mathScore > averageScore ) {3
			grade3 = "보다 높습니다 ";
		} else if (mathScore == averageScore) {
			grade3 = "입니다 ";
		} else {
			grade3 = "보다 낮습니다 ";
		}
		
		
		//출력
		System.out.println("당신의 영어점수는 평균 "+ grade );
		System.out.println("당신의 국어점수는 평균 "+ grade2);
		System.out.println("당신의 수학점수는 평균 "+ grade3);
		
		
		
	}

}

```