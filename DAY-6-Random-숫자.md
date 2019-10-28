```
package com.javalec.base;

import java.util.Random;

public class MainClass {
	
	public static void main(String [] args ) {
		double d = Math.random(); //random은 0~1사이의 
		System.out.println(d);
		System.out.println(d*10);
		for(int i = 1; i<=5; i++) {
			System.out.println(d);
		}
		
		Random random = new Random(); //random쓰는 변수 // 로또 숫자 랜덤 
		for(int i = 1; i<=6; i++) {
		int ii = random.nextInt(45);
		System.out.println(ii+1);
		
		}
	}
}

```