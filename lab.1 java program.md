**//write a programe to print "Hello World"**



class Main

{

&nbsp;	public static void main(String\[] args) {

&nbsp;		System.out.print("Hello World");

&nbsp;	}

}



**// write a program to print your name and enrollment no.**



class Main{

&nbsp;   public static void main(String\[] args)

&nbsp;   {

&nbsp;       System.out.println("Name:Nayan Choudhary");

&nbsp;       System.out.println("Enrollment no.:0873CS241105");

&nbsp;   }

}



**// print the following using System.out.println**



class Main {

&nbsp;   public static void main(String\[] args)

&nbsp;   {

&nbsp;       for (int i = 5; i >= 1; i -= 2) 

&nbsp;       { 

&nbsp;           for (int j = 1; j <= i; j++)

&nbsp;           {

&nbsp;               System.out.print("\*");

&nbsp;           }

&nbsp;           System.out.println(); 

&nbsp;       }

&nbsp;   }

}



**// Print your department name in single line** 



class Departmentname {

&nbsp;   public static void main(String\[] args)

&nbsp;   {

&nbsp;       String dept="Computer Scince and Engineering";

&nbsp;       

&nbsp;       System.out.println("Department:"+dept);

&nbsp;   }

}



**// modify the Hello World program to print three line of text**



class HelloThreeLine {

&nbsp;   public static void main(String\[] args) {

&nbsp;       String\[] lines = {

&nbsp;           "Hello, World!",

&nbsp;           "Welcome to Java Programming.",

&nbsp;           "Let's start learning with logic!"

&nbsp;       };



&nbsp;       for (int i = 0; i < lines.length; i++) {

&nbsp;           System.out.println(lines\[i]);

&nbsp;       }

&nbsp;   }

}



**// Write a program to print today's date (use System.out.println)**



import java.time.LocalDate;

class Todaydate {

&nbsp;   public static void main(String\[] args) 

&nbsp;   {

&nbsp;       LocalDate today = LocalDate.now();  

&nbsp;       System.out.println("Today Date " + today);

&nbsp;   }

}



**// write a program to display your collage name character by character**



class CollageNameChar{

&nbsp;   public static void main(String\[] args)

&nbsp;   {

&nbsp;       String Collage="Sri Aurobindo Institude of Technology";

&nbsp;       

&nbsp;       System.out.println("Collage name character by character:");

&nbsp;       for(int i=0;i<Collage.length();i++)

&nbsp;       {

&nbsp;           System.out.println(Collage.charAt(i));

&nbsp;       }

&nbsp;   }

}

