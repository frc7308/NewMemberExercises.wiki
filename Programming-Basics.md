HelloWorld.java
```java
public class HelloWorld
{

    public static void main(String[] args)
    {
        System.out.println("Hello, World!");
    }

}
```

***

Variables.java
```java
import java.util.Scanner;

public class Variables
{

    public static void main(String[] args)
    {
        Scanner reader = new Scanner(System.in);
        System.out.println("What's your name?");
        String name = reader.nextLine();
        reader.close();
        System.out.println("Hello, " + name + "!");
    }

}
```

***

FizzBuzz.java
```java
public class FizzBuzz {

    public static void main(String[] args) {
        for (int i = 0; i < 100; i++) {
            FizzBuzz(i);
        }
    }

    public static void FizzBuzz(int n) {
        String str = "";
        if (n % 3 == 0) {
            str += "Fizz";
        }
        if (n % 5 == 0) {
            str += "Buzz";
        }
        else if (n % 3 != 0) {
            str += n;
        }

        System.out.println(str);
    }

}
```