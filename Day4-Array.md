### Array 기본

```
package com.javalec.base;

public class MainClass {
	
	/*
	 
	 배열(Array) 
	 배열은 같은 자료형들 끼리 모아둔 하나의 집합 
	 자바에서 하나의 배열은 하나의 객체로 인식
	 변수는 하나의 data만을 가지고 있지만, 배열은 하나의 배열 변수에 여러개의 data를 가짐
	 
	 
	 배열선언방법
	 대괄호[]에 정수나 첨자(index)를 지정해서 배열을 선언
	     ( 예-[5] [안에 데이터 5개 들어올 수 있다])
	 new 연산자를 통해 메모리 할당을 받음
	 배열의 첨자(index)는  배열요소의 갯수를 의미하며 첨자는 0부터 시작
	     (예 : [10] --> [0]:10개의 데이터 중 0번의 데이터를 부른다)
	 배열의 길이를 알아보려면 배열명 뒤에 .length 를 사용
	 
	 
	 배열의 종류
	 1차원 배열: []
	 2차원 배열: [][]  
	
	 */
	
	public static void main(String[] args) {
		
//		String sun = "일요일 ";
//		System.out.println(sun);
		
		String[] ddate =new String[7];
		ddate[0]="Sun";
		ddate[1]="Mon";
		ddate[2]="Tue";
		ddate[3]="Wed";
		ddate[4]="Thr";
		ddate[5]="Fri";
		ddate[6]="Sat";
		
		for (int i=0; i<ddate.length; i++) { //<--- i <ddate.length에서 = 들어가면 에러 
		System.out.println(ddate[i]);
		
		}
		
		System.out.println("배열의 갯수는 "+ddate.length);
		
		System.out.println("=========================");
		
		String [] ddate2 = {"Sun","Mon","Tue","Wed","Thr","Fri","Sat"}; //배열에 데이터 입력할 때 {} 이용 

		for (int i=0; i<ddate2.length; i++) { //<--- i <ddate.length에서 = 들어가면 에러 
			System.out.println(ddate2[i]);
			
			}
		
		int [] num1 = {1,3,5,7,9,11,13};
		for(int i=0; i<num1.length; i++) {
		System.out.println(num1[i]);
		}
	
		for (int i = 0; i<num1.length;i++) 
			System.out.println(ddate[i]+"==>"+num1[i]);
		}
	
}

```


### 키를 입력받아, 신장 합계와 평균 신장 구하기 (Array, For, Scanner) 

```
		System.out.println("======================");
		int sum = 0;
		
		String[] name= {"james","Cathy","Kenny","Martin","Crystal"};
		int [] height=new int[name.length];
		
		Scanner scanner = new Scanner(System.in);
		
		for (int i = 0; i<height.length; i++) {
			System.out.print(name[i]+"의 신장을 입력하세요 : ");
			height[i]=scanner.nextInt();
			
		}
		
		
		for (int i = 0; i<name.length;i++) {
			System.out.println(name[i]+" "+height[i]);
		}
		
		for(int i = 0; i<height.length; i++) {  //<---height 배열값 모두 더해줘야지 
			sum= height[i]+sum;
		}
		System.out.println("신장합계는 : "+sum);
		System.out.println("신장평균 : "+sum/height.length);  //<--- /height.length 생각 칭찬해ㅐㅐ 
		
		

```

* 위 문제에서 전화번호 추가

```
System.out.println("======================");
		int sum = 0;
		
		String[] name= {"james","Cathy","Kenny","Martin","Crystal"};
		int [] height=new int[name.length];
		int [] number = new int [name.length];
		
		Scanner scanner = new Scanner(System.in);
		
		for(int i = 0; i<name.length; i++) {
			System.out.print(name[i]+"번호를 입력하세요 : ");
			number[i]=scanner.nextInt();
			
		}
		
		for (int i = 0; i<height.length; i++) {
			System.out.print(name[i]+"의 신장을 입력하세요 : ");
			height[i]=scanner.nextInt();
			
		}
		
		
		for (int i = 0; i<name.length;i++) {
			System.out.println(name[i]+" "+ number[i]+" " + height[i]+"cm");
		}
		
		for(int i = 0; i<height.length; i++) {//<---height 배열값 모두 더해줘야지 
			sum= height[i]+sum;
		}
		System.out.println("신장합계는 : "+sum);
		System.out.println("신장평균 : "+sum/name.length); //<--- /height.length 로 하든, name.length로 하든 결과 동일 

```

### 남자배구 국가대표 선수 명단

```
System.out.println("\t"+"남자 국가 대표 배구 선수 명단 ");
		
		int sum = 0;
		
		int [] no = {1,2,3,4,5,6,7,8,9,10,11,12,13,14};
		
		String[] name= {"황택의 ","나경복 ","정민수 ","이상욱 ","허수봉 ",
				"곽승석 ","정지석 ","최민호 ","진성태 ","조재성 ",
				"임동혁 ","곽명우 ","신영석 ", "김재휘 "};
		
		int [] height = {189,198,178,183,197,190,195,195,198,192,200,193,200,201};
		int sum1 = 0;
		
		
		for(int i = 0; i<height.length; i++) {//<---height 배열값 모두 더해줘야지 
			sum1= height[i]+sum1;
		
		}
		System.out.println("\t"+"순서"+"\t"+"이름"+"\t"+"신장");
		System.out.println("\t"+"--"+"\t"+"--"+"\t"+"--");
		
		for (int i = 0; i<height.length; i++) {
			System.out.println( "\t"+no[i]+"\t"+name[i]+"\t"+height[i]+"cm" );
			
		}
		
//		System.out.println("신장합계는 : "+sum1+"cm");
		System.out.println("\t"+"-----------------------");
		System.out.println("\t"+"신장평균 : "+sum1/height.length+"cm");

```

### 배구선수 최종 
* int no(순서번호) array준거를 그냥 i+1로 바꿈
* 신장 평균은 double로 
* //System.out.println("\t"+"평균신장 : "+String.format("%15.2f", sum1/height.length)+"cm"); //<— 평균신장 위에 sum을 double로 주고, %15.2f로 소숫점 2자리 까지만!! 

```
System.out.println("\t"+"남자 국가 대표 배구 선수 명단 ");
		
		int sum = 0;
		int i = 0; //<---array 쓰는 방법 말고!!!
		//int [] no = {1,2,3,4,5,6,7,8,9,10,11,12,13,14}; //
		
		String[] name= {"황택의 ","나경복 ","정민수 ","이상욱 ","허수봉 ",
				"곽승석 ","정지석 ","최민호 ","진성태 ","조재성 ",
				"임동혁 ","곽명우 ","신영석 ", "김재휘 "};
		
		int [] height = {189,198,178,183,197,190,195,195,198,192,200,193,200,201};
		int sum1 = 0;
		
		
		for(i = 0; i<height.length; i++) {//<---height 배열값 모두 더해줘야지 
			sum1= height[i]+sum1;
		
		}
		System.out.println("\t"+"순서"+"\t"+"이름"+"\t"+"신장");
		System.out.println("\t"+"---"+"\t"+"---"+"\t"+"---");
		
		for (i = 0; i<height.length; i++) {
			System.out.println( "\t"+ String.format("%2d", (i+1))+"\t"+name[i]+"\t"+height[i]+"cm" );
			
		}
		
//		System.out.println("신장합계는 : "+sum1+"cm");
		System.out.println("\t"+"-----------------------");
		System.out.println("\t"+"신장평균 : "+(double)sum1/height.length+"cm"); //<---double주기!!!

//System.out.println("\t"+"평균신장 : "+String.format("%15.2f", sum1/height.length)+"cm"); //<— 평균신장 위에 sum을 double로 주고, %15.2f로 소숫점 2자리 까지만!!

```

### 최대키 최소키 구하기

* https://coding-factory.tistory.com/254 배열 최소최대값 구하기 참고 
*  min = height[i]라고 두지 말고, min=i, max=i로 두고 키 큰 선수 이름을 name[max]라고 넣기 



```
System.out.println("\t"+"남자 국가 대표 배구 선수 명단 ");
		
		//int sum = 0;
		int i = 0; //<---array 쓰는 방법 말고!!!
		//int [] no = {1,2,3,4,5,6,7,8,9,10,11,12,13,14}; //
		
		
		
		String[] name= {"황택의 ","나경복 ","정민수 ","이상욱 ","허수봉 ",
				"곽승석 ","정지석 ","최민호 ","진성태 ","조재성 ",
				"임동혁 ","곽명우 ","신영석 ", "김재휘 "};
		
		int [] height = {189,198,178,183,197,190,195,195,198,192,200,193,200,201};
		
		//최대 최소키 구하기 
		int max = height[0];
		int min = height[0];
		for(i=0; i <height.length; i++) {
			if(max<height[i]) {
				max=i; //height[i]로 줬는데, 그러면 아래 이름에서 입력할때 불편함 
			}
			if(min>height[i]) {
				min=i; //
			}
		}
		
				
		int sum1 = 0;
		
		
		for(i = 0; i<height.length; i++) {//<---height 배열값 모두 더해줘야지 
			sum1= height[i]+sum1;
		
		}
		System.out.println("\t"+"순서"+"\t"+"이름"+"\t"+"신장");
		System.out.println("\t"+"---"+"\t"+"---"+"\t"+"---");
		
		for (i = 0; i<height.length; i++) {
			System.out.println( "\t"+ String.format("%2d", (i+1))+"\t"+name[i]+"\t"+height[i]+"cm" );
			//System.out.println("\t"+"평균신장 : "+String.format("%15.2f", sum1/height.length)+"cm"); //<— 신장평균 double!!!
			
		}
		
//		System.out.println("신장합계는 : "+sum1+"cm");
		System.out.println("\t"+"-----------------------");
		System.out.println("\t"+"평균신장 : "+(double)sum1/height.length+"cm"); //<-- 신장평균 double!!!
		System.out.println("신장이 제일 큰 선수는 "+ name[max] +"이고 "+height[max] +" cm입니다 "); //위에서 max,min 변수를 i로만 둬서 이름과 키 [i]값에 max,min대입 
		System.out.println("신장이 제일 큰 선수는 "+ name[min] +"이고 "+height[min] +" cm입니다 ");

```

### 국가대표 다른팀원 코드


```
Scanner scanner = new Scanner(System.in);
	
	String[] play = {"조현우","김승규","구성윤","홍철","이재익","이용","박지수","김진수","김영권","김민재","김문환","권경원","황인범","정우영","이재성","이동경","이강인","손흥민",
			"백승호","남태희","권창훈","황희찬","황의조","나상호","김신욱"};
	
	int[] height = {189,189,195,177,185,180,187,177,186,190,173,188,177,186,180,175,173,183,182,174,174,177,185,173,196};
	
	double heightSum = 0;
	
	
	for(int i = 0; i < play.length; i++) {
		heightSum = heightSum + height[i];
	}	
		
		System.out.println("남자 국가 대표 축구 선수 명단");
		System.out.println("순서\t이름\t신장"); //<---- 이렇게 쓸 수 있다니!!!! 
		System.out.println("--\t--\t---");
	for(int i = 0; i < play.length; i++) {
		System.out.println(String.format("%2d", (i+1))+"\t"+play[i]+"\t"+height[i]+"cm");
	}
	
	System.out.println("-----------------------");
	System.out.println("평균신장 : "+(heightSum / play.length)+" cm 이고,");

		
//최대 최소키 구하는 방법이 다름 신기함 
	int tall = 0;
	String big = " ";
	int shot = 0;
	String small = " ";
	
	
	
	for(int i = 0; i < play.length; i++) {
		if(tall < height[i]) {
			tall = height[i];
			big = play[i];
			
			}
	
			
		}
	
		
	for(int i =0; i <play.length; i++) {
		if(tall > height[i]) {
			shot = height[i];
			small = play[i];
		}
		
		
	}
	
	System.out.println("신장이 제일 큰 선수는 "+big+"이고 "+tall+" cm입니다");
	System.out.println("신장이 제일 작은 선수는 "+small+"이고 "+shot+" cm입니다");
	

	

}
}

```