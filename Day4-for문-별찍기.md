###  for 기본

```

package com.javalec.base;

public class MainClass { //for_02
	//class-method(function)

	public static void main(String[] args) {//main method가 시작하는 부분, 있는 그대로사용하
		
//	int i = 0;	
//	
//	for(i = 1; i<=10; i ++) {
//		
//		System.out.println(i);
//	}
////	System.out.println(i);for안에 있을때와 밖에 있을때 결과값 다름
		
		for(int j = 1; j<=10; j++) {
			//10번 돌기 
			for(int i = 1; i<=10; i ++) {
				System.out.println(j+":"+i); //i1~i10까지  
			}
		}

	}

}
```
### 아래 코드 결과값: 
1*1
2*1
2*2
3*1
3*2
3*3
4*1
4*2
4*3
4*4
5*1
5*2
5*3
5*4
5*5
6*1
6*2
6*3

```
int x=10;
		int y=10;
		
		for(int j = 1; j<=x; j++) {
			//10번 돌기 
			for(int i = 1; i<=j; i ++) {
				System.out.println(j+"*"+i); //i1~i10까지  
			}
		}


```


### 별증가, 감소 산 만들기


```
int x=5;
		int y=1;
		
		for(int j = 1; j<=x; j++) {
			//10번 돌기 
			for(int i = 1; i<=j; i ++) {
				System.out.print("*"); //i1~i10까지  
			}
			System.out.println();
		}	
		
		
		for(int j = 5; j>=y; j--) {
			//10번 돌기 
			for(int i = 1; i<=j; i ++) {
				System.out.print("*"); //i1~i10까지  
			}
			System.out.println();
		}	
```

### 별산 2개

* 기존 for문 밖에 감싸주는 for한번만 더 쓰면 오키

```
		int x=5;
		int y=1;
		
		for(int p=1; p<=2; p++) {
		
		for(int j = 1; j<=x; j++) {
			//10번 돌기 
			for(int i = 1; i<=j; i ++) {
				System.out.print("*"); //i1~i10까지  
			}
			System.out.println();
		}	
		
		
		for(int k = 5; k>=y; k--) {
			//10번 돌기 
			for(int i = 1; i<=k; i ++) {
				System.out.print("*"); //i1~i10까지  
			}
			System.out.println();
		}
		
		

```

### 숫자 피라미드 -scanner, string format추가

```
Scanner scanner = new Scanner(System.in);
		System.out.print("몇 단계의 피라미드를 구성할까요? : ");
		int inPut = scanner.nextInt();
		
		int x=inPut;
		int P=1; //<---- 새로운 변수 
		
		for(int j = 1; j<=x; j++) {
			//10번 돌기 
			for(int i = 1; i<=j; i ++) {
				System.out.print(String.format("%3d", P));  
				P++; //<----증가값 설정 
			}
			System.out.println();
		}	
```

### 10의 제곱근을 구하라

```
//내꺼  10의 10승은 인트로 처리 못해서 오류남.
//		int i = 10;
//		for(int j=0;j<=10; j++) {
//			System.out.println(i+"^"+j+"="+ String.format("%15d", (int)Math.pow(i, j)));
//		
//		}
//		
		//선생님꺼
		double x = 1;
		for(int i = 0; i<=10; i ++) {
			
			System.out.println("10^"+String.format("%3d", i)+"="+String.format("%15.0f", x));//double은  0.f로 표시 
			x=x*10;
		}

```

### 몇개의 숫자를 더할까요? 입력 받은 숫자 만큼 입력enter, 숫자 합 구하기

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);
		System.out.print("몇개의 숫자를 더할까요? : ");
		int circle = scanner.nextInt();
		
		int sum=0;
		
		System.out.println(circle+" 개 의 숫자를 입력하세요 : ");
		for(int i=0; i<circle; i++) { //<---이 안에서 입력받은 숫자 합계구하기 
			int inPut = scanner.nextInt();
			sum=inPut+sum;
		}
		
		

		
		System.out.println("입력한 숫자의 합은 "+sum+"입니다 ");

	}
```
