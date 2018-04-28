HelloWorld.java
```js
public class HelloWorld
{

    public static void main(String[] args)
    {
        System.out.println("Hello, World!");
    }

}```

Variables.java
```js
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

}```