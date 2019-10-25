### switch 

```
package com.javaTim.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		

		//char str = 'A'; //single quote '' 필요함 
		String month = "JANUARy";
		switch(month.toLowerCase()) {//tolowercase는 소문자포함 설정 
		case "january":
			System.out.println("Jan");
			break;
		case "february":
			System.out.println("Feb");
			break;
		case "march": 
			System.out.println("Mar");
		default:
			System.out.println("NOt Sure");
			break;
		}

	}

}
```

### for

* sum=sum+i; 를 //sum+=i;로도 표시 가능 


```
public static void main (String[] args ) {
	        	
	        	int count = 0;
	        	int sum = 0;
	        	
	        	for(int i=1; i<=1000; i++) {
	        		
	        		if(i%3==0&&i%5==0) {
	        			sum=sum+i; //sum+=i;
	        			count++;
	        			System.out.println("Founder number = "+i );
	        		}
	        		
	        		if(count == 5) {
	        			break;
	        		}
	        	}
	        	
	        	System.out.println("sum = "+sum);
	        	
	        }

```