```
package com.javalec.base;

public class MainClass {

	public static void main(String [] args ) {
		
		String str1 = "a";
		//시작 시간, 끝 시간 주고 for문 도는 동안 시간이 얼마나 걸리는지 알 수 있음 
		long startTime = System.currentTimeMillis();
		for (int i = 1; i<=10000; i++) {
			
			str1 = str1+"a";
		}
		long endTime = System.currentTimeMillis();
		System.out.println("TERM : "+(endTime - startTime));
	}
	
}

```