```

package com.javalec.base;

public class MainClass {

	public static void main(String[] args) {
		
		
//		for (int i = 1; i<=10; i++) {
//			System.out.println(i+"\t");     <-------ln아니고 print 로 와야함 
//			if (i % 2 == 0) {
//				System.out.println("\b");
//			}
//					
//
//		}
		
		for(int dan= 1; dan<10; dan++) {
		
			System.out.println("\n");
		for(int i = 2; i <=9; i++) {
			
			System.out.print(i+" X "+ dan + " = " +(i*dan)+"\t");
			
		}
		
		
		}
		
		
		

	}

}


```



### scanner이용, 입력한 숫자부터 구구단 출력하기 


```

package com.javalec.base;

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
		for(int i = startNumber; i <=9; i++) {
			
			System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
			
			}
		
		
		}
		

	}

}



```


### 입력한 숫자에서 2단만 더(5단 입력->5,6,7단 출력)

```

Scanner scanner = new Scanner(System.in);
		System.out.print("몇단을 출력할까요? : ");
		int startNumber = scanner.nextInt();
		
		for(int dan= 2; dan<10; dan++) {
		
			System.out.println("\n");
		for(int i = startNumber; i <= startNumber+2; i++) {       
//나빼고 2개 더 하는거니까 startNum+2 
			
			System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
			
			}
		
		
		}

```

### 입력한 값이 가운데 오고 +-1단씩만 출력하기(단, 1단과 10단은 나오지 않도록)

```

		Scanner scanner = new Scanner(System.in);
		System.out.print("몇단을 출력할까요? : ");
		int startNumber = scanner.nextInt();
		
		for(int dan= 2; dan<10; dan++) {
		
			System.out.println("\n");
		for(int i = startNumber-1 ; i <= startNumber+1; i++) {       
//입력한 값 기준으로 -1,+1 
			
			if (i > 1 && i < 10) {   //<-----얘가 핵심 
				
				System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
				
				}			
			
			}
		
		
		}

```

### 구구단 입력값에 따라 홀수단은 홀수값만, 짝수단은 짝수단만 출력하기(정렬이 바르지 않음)

```
package com.javalec.base;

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
		
//		Scanner scanner = new Scanner(System.in);
//		System.out.print("몇단을 출력할까요? : ");
//		int startNumber = scanner.nextInt();
//		
//		for(int dan= 2; dan<10; dan++) {
//		
//			System.out.println("\n");
//		for(int i = startNumber; i <= startNumber+2; i++) {       //나빼고 2개 더 하는거니까 startNum+2 
//			
//			System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
//			
//			}
//		
//		
//		}
		
		Scanner scanner = new Scanner(System.in);
		System.out.print("몇단을 출력할까요? : ");
		int startNumber = scanner.nextInt();
		
		for(int dan= 2; dan<10; dan++) {
		
			
			System.out.println("\n");
			
		for(int i = startNumber-1 ; i <= startNumber+1; i++) {       //나빼고 2개 더 하는거니까 startNum+2 
			
			if (i > 1 && i < 10) {   //<-----얘가 핵심 
		
//				if (i%2==0) {
//					for(int evenNum=2; evenNum<10; evenNum++) {
//						
//						System.out.print(i +" X "+ evenNum + " = " +(i*evenNum)+"\t");
//
//						}
//					
//						
//					}else if (i%2!=0) {
//						for (int oddNum=2; oddNum<10; oddNum++)
//						System.out.print(i +" X "+ oddNum + " = " +(i*oddNum)+"\t");
//				
//				}
				
			
				if(i%2==0&&dan%2==0) {
					System.out.print(i +" X "+ dan + " = " +(i*dan)+"\t");
					
				} else if (i%2!=0&&dan%2!=0)  {
					System.out.print("\t"+i +" X "+ dan + " = " +(i*dan)+"\t");
					
				}
				
				
			}
		
		
		}
		
		}
		

	}

}


```

