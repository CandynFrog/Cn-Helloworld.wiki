
## 학습

*hello world

``````
package helloworld;

public class helloworld {
public static void main(String[] args) {
	System.out.println("hi world");
}
}
``````

*구구단

while의 경우
``````
int i=1;
while(i<10) {
System.out.println(num*i);
i = i+1; }
``````

for의 경우
``````
for(int i=1; i<10; i++)
System.out.print(num*i);
``````

입력값 받아서하려면?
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