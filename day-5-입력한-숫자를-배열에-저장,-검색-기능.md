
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