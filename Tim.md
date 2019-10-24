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