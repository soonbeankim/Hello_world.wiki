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