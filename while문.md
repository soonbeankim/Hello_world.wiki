### 기본
```
package com.javalec.base;

public class MainClass {
	public static void main(String[] args) {
		int tot=0;
		for(int i = 1; i<=100; i++) {
			tot=tot+i;
		}
		System.out.println("sum: "+tot);
		
		
		tot=0;
		int i=0;
		while(i<=100) {
//이 안이 참일 때 반복한다 , 키오스트 시스템에 쓰임  while(true)라고 하면 무한 루핑
			tot=tot+i;
			i++;
			
		}
		System.out.println("Sum: "+tot);
		
	}

}

```

### 구글테스트 입력한 숫자 개별 값 합하기

* https://aristatait.tistory.com/54 참고

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		
		 int num = 0; 
         int sum = 0; 
         
         System.out.print("Enter the integer : ");
         Scanner scanner = new Scanner(System.in);
         num = scanner.nextInt();
         
         while(num!=0){
             
             sum += num%10;
             
             num /= 10;
         }
         System.out.println("Sum of digits : " +sum);
         
	}

}


```

### google test 선생님버전

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		int calcValue = 0; //몫
		int remainder = 0; //나머지
		int sum = 0; // 합
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("Enter an integer(0~9) : ");
		int inPutValue = scanner.nextInt();
		
		//12345%10=5
		//12345/10=1234
		//1234%10=4
		//1234/10=123
		
		calcValue = inPutValue;
		
		while(calcValue!=0) {
			remainder=calcValue%10;
			sum=sum+remainder;
			calcValue = calcValue/10;
			
		}

		System.out.println("Sum of digits : "+sum);
	}

}


```

### factorial while문으로 계산하기

* https://javainterviewpoint.com/java-program-to-find-factorial/ 참고

```
 System.out.print("Input your decimal no : ");
      Scanner scanner = new Scanner(System.in);
      
      int inPut = scanner.nextInt();
      int facT =1;
      int i = 1;
      
      
      while(i<=inPut) {
    	  facT=facT*i;
    	  i++;
    	  
      }
      
      System.out.println(inPut+"'s factorial value = "+ facT);

```

### factorial for문으로 (선생님버전)

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);
		System.out.print("Input your decimal no. : ");
		int inPutValue= scanner.nextInt();
		
		int result = 1;
		
		for(int i=1; i<=inPutValue; i++) {
			result *=i;
		}
		System.out.print(inPutValue +"'s factorial value = "+result);
	
		}

	
}


```