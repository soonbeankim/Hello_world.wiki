
```
//실패작 루프를 계속 돌고 있음ㅜ 
		System.out.println("입력할 숫자 갯수? : ");
		int num = scanner.nextInt();
		
		int[] inPut=new int[1000]; // 6말고 뭔가 있는거 같은데 
		
		for(int i=0; i<num; i++) {	
			System.out.print((i+1)+"의 숫 : ");
			inPut[i] = scanner.nextInt();
		}
		
		System.out.println("검색할 숫자는? ");
		int search  = scanner.nextInt();
		
		for(int i = 0; i<inPut.length; i++) {
			if (inPut[i] == search) {
				System.out.println(search+"의 위치는 "+(i+1)+"입니다 ");
			}else {
				System.out.println(search+" 는 존재하지 않습니다 ");
			}
		} 
```

```
package com.javalec.base;

import java.util.Scanner;

public class MainClass {

	public static void main(String[] args) {
		
		Scanner scanner = new Scanner(System.in);
		
//		int[] name = {1,2,3,4,5,6,7,8,9,10};
//		
//		System.out.println("Input score ");
//		
//		int[]inPutScore= new int[name.length];
//		int i = 0;
//		for( i = 0; i<inPutScore.length; i++) {
//			System.out.print((i+1)+"'s Score : ");
//			inPutScore[i]=scanner.nextInt();
//			
//		}
//		
//		System.out.println("----------Histogram-----------");
		
		
		
		
		//승재 
		/* 
		
		int[] cnt = {0,0,0,0,0,0,0,0,0,0};		// Score별 Count 저장 배열 
		
		System.out.println("Input score");		// Score 입력 
		for(int i=0;i<cnt.length;i++) {
			
			int sco = 0;
			
			System.out.print((i+1)+"의 Score : ");
			sco = scanner.nextInt();
			cnt[sco/10]++;						// 입력 받은 수 Count: [배열의 몇번째에 있다]증가++ <---얘가 포인

		}
		
		System.out.println("========== #Histogram ==========");		// Histogram 출력 
		
		for(int i=cnt.length;i>0;i--) { //점수: 부분과 #부분을 따로따로 for문으로 
			System.out.print(String.format("%2d", ((i-1)*10))+" : ");
			
			for(int j=0;j<cnt[i-1];j++) {		// 자리수 별 #출력 
				System.out.print("#");
			}
			
			System.out.println("");
			
		}
		 
		*/
		
		
		//선생님꺼
		
//		int [] histo= new int[10];
//		//누적 합계를 하기 위한 변수 초기화 //근데 안해도 잘 되던..?!
//		for(int i = 0; i<histo.length; i++) {
//			histo[i]=0;
//		}
//		System.out.println("Input Score : ");
//		for (int i = 0; i<histo.length; i++) {
//			System.out.print((i+1)+"의 score : ");
//			int k = scanner.nextInt();
//			histo[k/10]++; // 해당하는 숫자 방을 하나 증가시켜라!!! 
//		}
////		for(int i=0;i<histo.length; i++) {
////			System.out.println((i*10)+" : "+ histo[i]);
////		}
//		System.out.println("--------histogram----------");
//		for (int i = (histo.length-1);i>=0;i--) {
//			System.out.println(String.format("%3d", i*10)+" : ");
//		
//			for(int j=1; j<=histo[i]; j++);{
//			System.out.print("#");
//			}
//			System.out.println(); 
//		}
		
		
		
//		int nine = inPutScore[0];
//		int eight = inPutScore[0];
//		for(int n=0; n<inPutScore.length; n++) {
//			
//			if(inPutScore[n]>=90) {
//				nine = n;
//				System.out.println("90 이상 : "+name[n]);
//			}else if (inPutScore[n]>=80) {
//				eight = n;
//				System.out.println("80 이상 : "+name[n]);
//			}
//			
//		}
		

		
		System.out.println("입력할 숫자 갯수? : ");
		int num = scanner.nextInt();
		
		int[] inPut=new int[100]; // 6말고 뭔가 있는거 같은데 
		
		for(int i=0; i<num; i++) {	
			System.out.print((i+1)+"의 숫 : ");
			inPut[i] = scanner.nextInt();
		}
		
		System.out.print("검색할 숫자는? ");
		int search  = scanner.nextInt();
		
		for(int i = 0; i<num; i++) { 
			if (inPut [i]== search) {
				System.out.println(search+"의 위치는 "+(i+1)+"입니다 ");
				break;
			}
			else {
				System.out.println(search+" 는 존재하지 않습니다 ");
				break;
			}
		} 
		
		
		
		//기본 타입값 검색
//		   Arrays.sort(inPut);
//
//		   int index = Arrays.binarySearch(inPut, search);
//
//		   System.out.println("찾은 인덱스: " + index);
		//출처: https://altongmon.tistory.com/214 [IOS를 Java]
		
		

	}

}

```