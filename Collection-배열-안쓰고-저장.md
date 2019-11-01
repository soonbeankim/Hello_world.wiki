```
package com.javalec.base;

import java.util.ArrayList;

public class MainClass {

	public static void main(String[] args) {
		/*
		 * Collection:자료구조 
			List 계열 Collection 
			-가장 많이 사용되는 자료 구조형
			-배열 구조와 비슷하지만, 선언시 크기를 정하지 않음
		 */
		
		System.out.println("===============");
		System.out.println("ArrayList");
		System.out.println("===============");
		
		// ArrayList에 자료 추가:ArrayList치고 컨트롤 스페이스 
		ArrayList<String> arrayList = new ArrayList<String>();
		// <데이터 타입 입력 >
		arrayList.add("str1");
		arrayList.add("str2");
		arrayList.add("str3");
		arrayList.add("str4");
		arrayList.add("str5");
		arrayList.add("str6");
		arrayList.add("str7");
		arrayList.add("str8");
		
		//ArrayList자료 출력 
		System.out.println(arrayList);
		System.out.println(arrayList.toString());
		System.out.println(arrayList.size()); //몇개들었냐 데이터 
		System.out.println(arrayList.get(0)); //가져와
		
		for(String i : arrayList) {  //심플버전 
			System.out.println(i);
		}
	}

}


```