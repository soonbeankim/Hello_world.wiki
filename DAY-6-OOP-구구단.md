### 메인클래스

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("몇단을 출력할까요? : ");
		int startNumber = scanner.nextInt();

		Gugudan seo = new Gugudan();
		int k = seo.gugudanCalc(startNumber);
		 
		//EvenOdd seo1 = new EvenOdd();
		//String chk = seo1.evenOddCal(sum);
		
		
	}

}

```

### 구구단 연산

```
package com.javalec.base;

public class Gugudan {


	//field
	
	
	//constructor
	public Gugudan() {
		
	}
		
	
	
	//method
	
	
	public int gugudanCalc(int startNumber) {
	for(int dan= 2; dan<10; dan++) {
		System.out.println("\n");
	for(int i = startNumber; i <startNumber+1 ; i++) {
		
		System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
		
		}
	
	
	}
	return startNumber;
	
	}
}


```

### 구구단 연산 class 손질
```
package com.javalec.base;

public class Gugudan {


	//field
	
	
	//constructor
	public Gugudan() {
		
	}
		
	
	
	//method
	
	
	public void gugudanCalc(int startNumber) {
	for(int dan= 2; dan<10; dan++) {
		System.out.println("\n");
	for(int i = startNumber; i <startNumber+1 ; i++) {
		
		System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
		

		}
	
	
	}
	
	
	}
}
```

### main class 손질

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("몇단을 출력할까요? : ");
		int startNumber = scanner.nextInt();

		Gugudan seo = new Gugudan();
		seo.gugudanCalc(startNumber);
		
	
		
	
		
		
		
	}

}

```