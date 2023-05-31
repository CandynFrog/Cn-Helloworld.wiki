# 계산기

``````
	public static void main(String[] args)
	{
		System.out.println("더할 숫자 두개를 입력하세요 : ");
		Scanner sc = new Scanner(System.in);
        int a, b;
        a = sc.nextInt();
        b = sc.nextInt();
        System.out.printf("%d, %d 두 수의 합은 %d 입니다", a , b, a+b);
        sc.close();
	}
}
``````
띄어쓰기로 숫자를 구분하기에 따로 int를 a와 b 두번 칠 필요는 없었다
따로 빼도 띄어쓰기로 구분하긴 했음

# 캘린더 구현

*특정 년도 특정 달의 마지막날 구하기
``````
public class ent {
	public static void main(String[] args)
	{
		Scanner sc = new Scanner(System.in);
		Calendar cal = Calendar.getInstance();
		System.out.println("년도와 달을 입력하세요");
		int a = sc.nextInt();
		int b = sc.nextInt();
		cal.set(a, b-1, 1);
		int c = cal.getActualMaximum(Calendar.DAY_OF_MONTH);
		System.out.printf("%d년 %d월의 마지막 날은 %d일이다", a, b, c);
		sc.close();
	}
	}
``````
월의 경우 0부터 시작이 디폴트이므로 -1을 해줘야 원하는 값이 나온다

*특정년도의 특정달 마지막날 구하기(숫자외 입력 혹은 1~12외의 달에 대해 물을시 되묻기 포함)
``````
	public static void main(String[] args)
	{
		Scanner sc = new Scanner(System.in);
		boolean booTrue = true;
		Calendar cal = Calendar.getInstance();
		System.out.println("년도를 입력하세요");
		while(!sc.hasNextInt())
		{
			sc.next();
			System.out.println("제대로 된 연도를 입력해주세요\n");
		}
		int a = sc.nextInt();
		while(booTrue)
		{
		System.out.println("원하는 달을 입력하세요");
		while(!sc.hasNextInt())
		{
			sc.next();
			System.out.println("제대로 된 달을 입력해주세요\n");
		}
		int b = sc.nextInt();
		    if(b<13&b>=1)
	{
	cal.set(a, b-1, 1);
	int c = cal.getActualMaximum(Calendar.DAY_OF_MONTH);

	System.out.printf("%d년 %d월의 마지막 날은 %d일이다\n", a, b, c);
	break;
	}
		    else
			{
				System.out.println("제대로 된 달을 입력해주세요\n");
				continue;
		}
			}
		sc.close();
}
``````

*제대로 된 원하는 년, 원하는 달의 달력 뽑기 구현
``````
	public static void main(String[] args)
	{
		Scanner sc = new Scanner(System.in);
		String PROMPT="cal> ";
		boolean booTrue = true;
		Calendar cal = Calendar.getInstance();
			System.out.println("년도를 입력하세요");
			System.out.print(PROMPT);
		while(!sc.hasNextInt())
		{
			sc.next();
			System.out.println("제대로 된 연도를 입력해주세요\n");
			System.out.print(PROMPT);
		}
		int a = sc.nextInt();
		System.out.println("반복 횟수를 입력하세요");
		System.out.print(PROMPT);
		while(!sc.hasNextInt())
		{
			sc.next();
			System.out.println("제대로 된 숫자를 입력해주세요\n");
			System.out.print(PROMPT);
				}
		int w = sc.nextInt();
		for(int p=0; p<w; p++)
		while(booTrue)
		{
		System.out.println("원하는 달을 입력하세요");
		System.out.print(PROMPT);
		while(!sc.hasNextInt())
		{
			sc.next();
			System.out.println("제대로 된 달을 입력해주세요\n");
			System.out.print(PROMPT);
		}
			int b = sc.nextInt();
		    if(b<13&b>=1)
	{
	cal.set(a, b-1, 1);
	int c = cal.getActualMaximum(Calendar.DAY_OF_MONTH); 
	int d = cal.get(Calendar.DAY_OF_WEEK);
    {
  System.out.println("--------" +a+ "년" +b+ "월-------");
  System.out.println(" 일  월  화  수   목  금  토");
  for(int x=1; x<=c; x++)
  {
		if(x==1) {
			for(int j=1; j<d; j++) {
				System.out.print("    ");
			}
		}
		if(x<10) { 
			System.out.print(" ");
		}
		System.out.print(" "+x+" ");
		if(d%7==0) { 
			System.out.println();
		}
		d++;
  }
  System.out.printf("%n");
  System.out.printf("-----------------------%n");
    }
	break;
	}
		    else
			{
				System.out.println("제대로 된 달을 입력해주세요\n");
				System.out.print(PROMPT);
				continue;
		}
			}
		sc.close();
		System.out.println("End");
}
}
``````