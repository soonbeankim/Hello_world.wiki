
### 학생수가 4명이고 과목 3과목일 때 점수 합계와 평균 구하기 기능 추가

* 2차배열로 

* scanner로 입력받은 값을 array에 저장하는 방법!!
```
int [] koreanInPut = new int[name.length];
koreanInPut[j]=scanner.nextInt();	//입력받은 값을 koreanInPut array에 저장!
```


```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner scanner = new Scanner(System.in);
		
		
//		String[] subject = {"Korean", "English", "Mathmatics"};
//		String[] name = {"No1","No2","No3","No4"};
//		//int [] inPut = {1,2,3,4};	
//		
//		for(int k=0; k<subject.length; k++) {
//			System.out.println(subject[k]+" 성적을 입력  : ");
//		
//			for (int i=0; i<name.length; i++) {
//				System.out.print(name[i]+"성적은? :");
//				int inPutK = scanner.nextInt();
//				int inPutK = scanner.nextInt();
//				sum=inPutK+sum;
//			
//			
//			}
//		}
		String[] name= {"No1","No2","No3","No4"};
		String[] subject = {"Korean", "English", "Mathmatics"};
//		int[] korean;
//		korean=new int[name.length];
//		int[] english=new int[name.length];
//		int[] mathMatics= new int [name.length];
//		
//		for(int k=0; k<3;k++) {
//			System.out.println(subject[k]+"성적을 입력하세요 : ");
//			
//			for(int i = 0; i<name.length; i++) {
//				System.out.println(name[i]+"성적은 : ");
//			int korean = scanner.nextInt();
//				
//				
//			}
//		}
		
		//2차배열 활용 
		
		int [][]korean = new int[name.length][];
		int [] koreanInPut = new int[name.length];
		
		int [][]english = new int [name.length][];
		int [] englishInPut = new int [name.length];
		
		int [][]math = new int [name.length][];
		int [] mathInPut = new int [name.length];
		int [] sum = new int[name.length];
		
		
		//for (int i = 0; i<subject.length; i++) {
			System.out.println(subject[0]+" 성적을 입력하세요 ");
			
			
			for(int j=0; j<name.length; j++) {
				System.out.print(name[j]+" 의 성적은 : ");
				koreanInPut[j]=scanner.nextInt();	
				
			}
		//}
			
			System.out.println(subject[1]+" 성적을 입력하세요 ");
			
			
			for(int d=0; d<name.length; d++) {
				System.out.print(name[d]+" 의 성적은 : ");
				englishInPut[d]=scanner.nextInt();		
				
			}
			
			System.out.println(subject[2]+" 성적을 입력하세요 ");
			
			
			for(int j=0; j<name.length; j++) {
				System.out.print(name[j]+" 의 성적은 : ");
				mathInPut[j]=scanner.nextInt();		
				
			}
			for(int s=0; s<name.length; s++) {
				sum[s]=koreanInPut[s]+englishInPut[s]+mathInPut[s];
			}
			
		
		System.out.println("\tKorean\tEnglsih\tMathmatics\tTotal");
		for (int k=0; k<name.length; k++) {
			
			System.out.println(name[k]+"\t"+koreanInPut[k]+"\t"+englishInPut[k]+"\t"+mathInPut[k]+"\t"+sum[k]+"\t"+sum[k]/subject.length);
		
		}
		
		
		
		
	}

}


```

### 2차 배열인 줄 알았으나, [][]를 죽이고도 똑같은 결과가 나옴 


```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner scanner = new Scanner(System.in);
		
		
//		String[] subject = {"Korean", "English", "Mathmatics"};
//		String[] name = {"No1","No2","No3","No4"};
//		//int [] inPut = {1,2,3,4};	
//		
//		for(int k=0; k<subject.length; k++) {
//			System.out.println(subject[k]+" 성적을 입력  : ");
//		
//			for (int i=0; i<name.length; i++) {
//				System.out.print(name[i]+"성적은? :");
//				int inPutK = scanner.nextInt();
//				int inPutK = scanner.nextInt();
//				sum=inPutK+sum;
//			
//			
//			}
//		}
		String[] name= {"No1","No2","No3","No4"};
		String[] subject = {"Korean", "English", "Mathmatics"};
//		int[] korean;
//		korean=new int[name.length];
//		int[] english=new int[name.length];
//		int[] mathMatics= new int [name.length];
//		
//		for(int k=0; k<3;k++) {
//			System.out.println(subject[k]+"성적을 입력하세요 : ");
//			
//			for(int i = 0; i<name.length; i++) {
//				System.out.println(name[i]+"성적은 : ");
//			int korean = scanner.nextInt();
//				
//				
//			}
//		}
		
		//2차배열 활용 ?
		
		//int [][]korean = new int[name.length][];
		int [] koreanInPut = new int[name.length];
		
		//int [][]english = new int [name.length][];
		int [] englishInPut = new int [name.length];
		
		//int [][]math = new int [name.length][];
		int [] mathInPut = new int [name.length];
		int [] sum = new int[name.length];
		
		
		//for (int i = 0; i<subject.length; i++) {
			System.out.println(subject[0]+" 성적을 입력하세요 ");
			
			
			for(int j=0; j<name.length; j++) {
				System.out.print(name[j]+" 의 성적은 : ");
				koreanInPut[j]=scanner.nextInt();	//입력받은 값을 koreanInPut array에 저장!
				
			}
		//}
			
			System.out.println(subject[1]+" 성적을 입력하세요 ");
			
			
			for(int d=0; d<name.length; d++) {
				System.out.print(name[d]+" 의 성적은 : ");
				englishInPut[d]=scanner.nextInt();		
				
			}
			
			System.out.println(subject[2]+" 성적을 입력하세요 ");
			
			
			for(int j=0; j<name.length; j++) {
				System.out.print(name[j]+" 의 성적은 : ");
				mathInPut[j]=scanner.nextInt();		
				
			}
			for(int s=0; s<name.length; s++) {
				sum[s]=koreanInPut[s]+englishInPut[s]+mathInPut[s];
			}
			
		
		System.out.println("\tKorean\tEnglsih\tMathmatics\tTotal");
		for (int k=0; k<name.length; k++) {
			
			System.out.println(name[k]+"\t"+koreanInPut[k]+"\t"+englishInPut[k]+"\t"+mathInPut[k]+"\t"+sum[k]+"\t"+sum[k]/subject.length);
		
		}
		//2차배열 활용 끝 
		
		
		
		
		
		
		
		
		
		
	}

}


```

### 평균을 소숫점 두자리만 나오도록
* String.format("%4.2f", sum[k]/subject.length) 로 설정하고, int [] sum을 double [] sum 으로 바꿔줘야함!!


```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner scanner = new Scanner(System.in);
		
		
//		String[] subject = {"Korean", "English", "Mathmatics"};
//		String[] name = {"No1","No2","No3","No4"};
//		//int [] inPut = {1,2,3,4};	
//		
//		for(int k=0; k<subject.length; k++) {
//			System.out.println(subject[k]+" 성적을 입력  : ");
//		
//			for (int i=0; i<name.length; i++) {
//				System.out.print(name[i]+"성적은? :");
//				int inPutK = scanner.nextInt();
//				int inPutK = scanner.nextInt();
//				sum=inPutK+sum;
//			
//			
//			}
//		}
//		String[] name= {"No1","No2","No3","No4"};
//		String[] subject = {"Korean", "English", "Mathmatics"};
//		int[] korean;
//		korean=new int[name.length];
//		int[] english=new int[name.length];
//		int[] mathMatics= new int [name.length];
//		
//		for(int k=0; k<3;k++) {
//			System.out.println(subject[k]+"성적을 입력하세요 : ");
//			
//			for(int i = 0; i<name.length; i++) {
//				System.out.println(name[i]+"성적은 : ");
//			int korean = scanner.nextInt();
//				
//				
//			}
//		}
		
		//2차배열 활용 
		String[] name= {"No1","No2","No3","No4"};
		String[] subject = {"Korean", "English", "Mathmatics"};
		//int [][]korean = new int[name.length][];
		int [] koreanInPut = new int[name.length];
		
		//int [][]english = new int [name.length][];
		int [] englishInPut = new int [name.length];
		
		//int [][]math = new int [name.length][];
		int [] mathInPut = new int [name.length];
		double [] sum = new double[name.length];
		
		//for (int i = 0; i<subject.length; i++) {
			System.out.println(subject[0]+" 성적을 입력하세요 ");
		
			for(int j=0; j<name.length; j++) {
				System.out.print(name[j]+" 의 성적은 : ");
				koreanInPut[j]=scanner.nextInt();	//입력받은 값을 koreanInPut array에 저장!
				
			}
		//}
			System.out.println(subject[1]+" 성적을 입력하세요 ");
			
			
			for(int d=0; d<name.length; d++) {
				System.out.print(name[d]+" 의 성적은 : ");
				englishInPut[d]=scanner.nextInt();		
				
			}
			
			System.out.println(subject[2]+" 성적을 입력하세요 ");
			
			for(int j=0; j<name.length; j++) {
				System.out.print(name[j]+" 의 성적은 : ");
				mathInPut[j]=scanner.nextInt();		
				
			}
			for(int s=0; s<name.length; s++) {
				sum[s]=koreanInPut[s]+englishInPut[s]+mathInPut[s];
			}
			
		System.out.println("\tKorean\tEnglsih\t\tMathmatics\tTotal\tAverage");
		for (int k=0; k<name.length; k++) {
			
			System.out.println(name[k]+"\t"+koreanInPut[k]+"\t"+englishInPut[k]+"\t\t"+mathInPut[k]+"\t\t"+sum[k]+"\t"+String.format("%4.2f", sum[k]/subject.length));
		//String.format("%4.2f", sum[k]/subject.length)
			//(double)sum[k]/subject.length
		}
//		int highAve=0;
//		for()
//		System.out.println("가장 높은 평균점수를 가진 학생은 "+ " 점 이고 "+" 이다.");
	
		//2차배열 활용 끝 
		
		
	}

}


```


### 숫자가 가운데 정렬로 올 수 있도록
* String.format("%4d", englishInPut[k]) //%뒤에 숫자 대소 활용



```
System.out.println("\tKorean\t\tEnglsih\t\tMathmatics\tTotal\t\tAverage");
		for (int k=0; k<name.length; k++) {
			
			System.out.println(name[k]+"\t"+String.format("%4d", koreanInPut[k])
			+"\t\t"+String.format("%4d", englishInPut[k])
			+"\t\t"+String.format("%6d", mathInPut[k])
			+"\t\t"+String.format("%3d", (int)sum[k])
			+"\t\t"+String.format("%6.2f", sum[k]/subject.length));

```