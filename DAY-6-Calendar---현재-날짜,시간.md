# 현재 날짜 시간 년도 짜기

```
package com.javalec.base;

import java.util.Calendar;

public class MainClass {

	public static void main(String[] args) {
		// 현재 날짜와 시간 짜기 

		Calendar calendar = Calendar.getInstance();
		int year=calendar.get(Calendar.YEAR);
		//System.out.println(year);
		
		int month = calendar.get(Calendar.MONTH)+1;
	package com.javalec.base;

import java.util.Calendar;

public class MainClass {

	public static void main(String[] args) {
		// 현재 날짜와 시간 짜기 

		Calendar calendar = Calendar.getInstance();
		int year=calendar.get(Calendar.YEAR);
		//System.out.println(year);
		
		int month = calendar.get(Calendar.MONTH)+1;
		int day = calendar.get(Calendar.DAY_OF_MONTH);
		int hour = calendar.get(Calendar.HOUR_OF_DAY);
		int minute = calendar.get(Calendar.MINUTE);
		int second = calendar.get(Calendar.SECOND);
		
		System.out.println(year+"/"+month+"/" +day);
		System.out.println(hour+":"+ minute+":"+second);
		
		
		
	}

}
	int day = calendar.get(Calendar.DAY_OF_MONTH);
		int hour = calendar.get(Calendar.HOUR_OF_DAY);
		int minute = calendar.get(Calendar.MINUTE);
		int second = calendar.get(Calendar.SECOND);
		
		System.out.println(year+"/"+month+"/" +day);
		System.out.println(hour+":"+ minute+":"+second);
		
		
		
	}

}


```