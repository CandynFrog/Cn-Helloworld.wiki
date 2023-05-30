
## Hello World

*hello world
``````
package helloworld;

public class helloworld {
public static void main(String[] args) {
	System.out.println("hi world");
}
}
``````

##구구단

*while의 경우
``````
int i=1;
while(i<10) {
System.out.println(num*i);
i = i+1; }
``````

*for의 경우
``````
for(int i=1; i<10; i++)
System.out.print(num*i);
``````

*입력값 받아서하려면?
``````
import java.util.Scanner;

public class GuGudan {
     public static void main(String[] args) {
    	        System.out.println("구구단 중 출력할 단은? : ");
    	        Scanner scanner = new Scanner(System.in);
    	        int number = scanner.nextInt();
    	        System.out.println("number : " + number);
    	        int z = number;
    	        int x = 1; 
       	        while(x<10) {
    	        	System.out.println(x*z);
    	        	x = x+1;
    	        }
    	        }
}
``````
``````
import java.util.Scanner;

public class GuGudan {
     public static void main(String[] args) {
    	        System.out.println("구구단 중 출력할 단은? : ");
    	        Scanner scanner = new Scanner(System.in);
    	        int number = scanner.nextInt();
    	        System.out.println("number : " + number);
                for(int y=1; y<10; y++)
                System.out.println(number*y);
               }
}
``````

*반복 1
``````        
       for(int b=2; b<10;b++)
    	   for(int a=1; a<10;a++)
		 System.out.println(a*b);
`````` 
이 경우 2~9단까지가 정상출력

*반복2
`````` 
       for(int b=1; b<10;b++)
    	   for(int a=2; a<10;a++)
		 System.out.println(a*b);
`````` 
이 경우 1단부터 나오는데 그나마도 x1 부분이 없음

 반복1=2x1 2x2 2x3...
       3x1 3x2 3x4...
     
 반복2=1x2 1x3 1x4...
       2x2 2x3 2x4...

why? = 맨앞의 것부터 먼저 처리하기 때문

*while문과의 혼용
`````` 
    	 int b=2;
       			 while(b<10)
       			 {
       				 for(int a=1; a<10; a++)
    				System.out.println(a*b);
    				b = b+1;
    			 }
`````` 

이 경우 안에서 a값부터 처리
<br>1x2 2x2 3x2 4x2...9x2까지 가고
<br>1x3 2x3 3x3 4x3...9x3이런식으로 처리됨
<br>괄호안의 것이 우선시 되는것

*메소드를 이용한 처리
``````
	public static int[] calculate(int times) {
		 int[] result = new int[9];
	        for (int i = 0; i < result.length; i++) {
	        	result[i]=times*(i+1);
	        }
	        return result;
	    }
	    public static void print(int[] result) {
	        for(int i = 0; i < result.length; i++) {
	        	 System.out.println(result[i]);
	        }
	    }
	   	    public static void main(String[] args) {
	   	        for (int j = 2; j < 10; j++) {
	            int[] result = calculate(j);
	            		print(result);
	   	    }
} 	    
`````` 

*과제1
`````` 
public static void main(String[] args)
{
	 System.out.println("몇단까지 출력할까요? : ");
  Scanner scanner = new Scanner(System.in);
  int number = scanner.nextInt();
  for(int a=2; a<=number; a++)
  for(int b=1; b<10;b++)
	 System.out.println(a*b);
}
`````` 

*과제2
`````` 
public static void main(String[] args)
{
	System.out.println("몇단까지 출력할까요? : ");
	Scanner scanner = new Scanner(System.in);
	String inputValue = scanner.nextLine();
	String[] splitedValue = inputValue.split(",");
	int first = Integer.parseInt(splitedValue[0]);
	int second = Integer.parseInt(splitedValue[1]);
	for(int a=2; a<=first; a++)
		for(int b=1; b<second;b++)
			System.out.println(a*b);
}
`````` 