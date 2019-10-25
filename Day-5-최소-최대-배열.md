```

package com.javalec.base;

import java.util.Scanner;

public class MainClass { //최대, 최소값 구하기 

	public static void main(String[] args) {
//		Scanner scanner = new Scanner(System.in);
//		int [] noArray = new int[100];
//		
//		System.out.print("입력할 숫자의 갯수는? (100	개 미만) : ");
//		int noCount = scanner.nextInt();
//		
//		for (int i=0; i < noCount; i++) {
//			System.out.println((i+1)+" 번의 숫자는? ");
//			noArray[i]=scanner.nextInt();
//			
//	}
//		int maxValue = noArray[0]; //가장 큰 밸류 찾기 
//		int maxLocation = 0; //가장 큰 밸류값의 위치(순서:0부터 시작하니까 쉽게이해위해 +1 )
//		for (int i=0; i<noCount; i++) {
//			if(noArray[i]>maxValue) {
//				maxValue = noArray[i];
//				maxLocation= i+1;
//				
//				
//			}
//			
//		}
//		System.out.println("입력할 숫자 중 최대 값은 "+maxValue+" 이고 " + maxLocation+" 번째 입니다 ");
		
		//array 3개 필요(과목, 학생이름, 성적)
		String[] subject = {"Korean", "English", "Mathmatics"};
		String[] name = {"No1","No2","No3","No4"};
		int [] Score = new int [name.length];
		//int [] score = new int[name.length]; //음........각 과목당 점수 어래이를 만들어야하나 
		
		int i = 0;
		int sum = 0;
		
		Scanner scanner = new Scanner(System.in);
		
		// int[] a= new int[10];
		//a[i]=scan.nextInt();
		
		for(i=0; i<=subject.length; i++) {
			System.out.println(subject[i]+" 성적을 입력  : ");
		
			for (i=0; i<name.length; i++) {
				System.out.print(name[i]+"성적은? :");
				int inPutK = scanner.nextInt();
				sum=inPutK+sum;
			
			
			}
		}
		
//		for(i=1; i<=subject.length; i++) {
//			System.out.println(subject[i]+" 성적을 입력  : ");
//			
//			for (i=0; i<subject.length; i++) {
//				System.out.print(name[i]+"성적은? :");
//				int inPutE = scanner.nextInt();
//				sum=inPutE+sum;
//				}
//			}
//		
//		for(i=2; i<=subject.length; i++) {
//			System.out.println(subject[i]+" 성적을 입력  : ");
//			
//			for (i=0; i<subject.length; i++) {
//				System.out.print(name[i]+"성적은? :");
//				int inPutE = scanner.nextInt();
//				sum=inPutE+sum;
//				}
//			}
		//하나로 포문 돌리고 돌리고 가능할거같은데.... 

		System.out.println("\tkorean\tEnglish"+"\t"+"Mathmatics\tTotal");
		
		for(i=0;i<name.length; i++) {
			
			//System.out.println(name[i]+"\t"+inPutK);
		}
		
	}
	

}

```