### 성공자의 코드 
* scanner입력값을 array저장
* 점수/10=num[1~9숫자]++ 예) 93/10= num[9]++

 * * * 

```
		int[] cnt = {0,0,0,0,0,0,0,0,0,0};		// Score별 Count 저장 배열 
		
		System.out.println("Input score");		// Score 입력 
		for(int i=0;i<cnt.length;i++) {
			
			int sco = 0;
			
			System.out.print((i+1)+"의 Score : ");
			sco = scanner.nextInt();
			cnt[sco/10]++;						// 입력 받은 수 Count

		}
		
		System.out.println("========== #Histogram ==========");		// Histogram 출력 
		
		for(int i=cnt.length;i>0;i--) { //점수: 부분과 #부분을 따로따로 for문으로 
			System.out.print(String.format("%2d", ((i-1)*10))+" : ");
			
			for(int j=0;j<cnt[i-1];j++) {		// 자리수 별 #출력 
				System.out.print("#");
			}
			
			System.out.println("");
			
		}

```
