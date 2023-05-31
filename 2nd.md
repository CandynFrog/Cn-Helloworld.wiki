##캘린더 구현

*특정 년도 특정 달의 마지막날 구하기
``````
import java.util.Calendar;
import java.util.Scanner;

public class ent {
public static void main(String[] args)
{
	Scanner sc = new Scanner(System.in);
	Calendar cal = Calendar.getInstance();
	System.out.println("년도를 입력하세요");
	int a = sc.nextInt();
	System.out.println("달을 입력하세요");
	int b = sc.nextInt();
	cal.set(a, b-1, 1);
	int c = cal.getActualMaximum(Calendar.DAY_OF_MONTH);
	System.out.printf("%d년 %d월의 마지막 날은 %d일이다", a, b, c);
	sc.close();
}
}
``````
월의 경우 0부터 시작이 디폴트이므로 -1을 해줘야 원하는 값이 나온다