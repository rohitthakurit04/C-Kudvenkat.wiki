//Reading and Writing to Console
// #video 2 by Kudvenkat
using System;
    class Program
    {
        static void Main()
        {
            Console.WriteLine("Please Enetr your name");

              string Username =  Console.ReadLine();
            **  //concatenation**
             Console.WriteLine("Hello " + Username);
            **  //place holder**
             Console.WriteLine("Hello {0}" ,Username);
    }
    }
//built-in-datatypes in c#
// #video 3 by Kudvenkat
using System;

 
    class Program
    {
        static void Main()
        {
        bool b;
        Console.WriteLine("Min Value {0}", int.MaxValue);
            
        }
    }
//escape character in c#
// #video 4 by Kudvenkat
using System;

 
    class Program
    {
        static void Main()
        {
        bool b;
      **  //Escape Character**
        string path = "C:\\Users\\2914\\Desktop\\Rohit\\Procedure_updates_03-01-2022";
        Console.WriteLine(path);
      **  //verbatim symbol **
        string path1 = @"C:\Users\2914\Desktop\Rohit\Procedure_updates_03-01-2022";
        Console.WriteLine(path1);
        
        }
    }

#video 5
Operators in C# by kudvenkat
using System;

 
    class Program
    {
        static void Main()
        {
        //initialize
        int number = 10;
        //comparison
        if(number == 10)
        {
            Console.WriteLine("hello you won 10 points");
        }

        }
    }
---Ternary operator
using System;

 
    class Program
    {
        static void Main()
        {
        int num = 10;
        bool isnum10;
        //ternary operator

        isnum10 = num == 10 ? true : false;

        if(isnum10)
        {
            Console.WriteLine("Hi you won 10 points");
        }
       }
    }
#video 6 nullable types
using System;

 
    class Program
    {
        static void Main()
        {
        //nullable types
        
         bool? AreYouMajor =  null;

        if(AreYouMajor == true)
        {
            Console.WriteLine("User is major");
        }
        else if (AreYouMajor ==  false)
        {
            Console.WriteLine("User is minor");
        }
        else 
        {
            Console.WriteLine("User is not selected any option");
        }

      }
    }
-------------------null coalescing operator ??
int availabletickets ;
int? ticketsonSale = null;
availabletickets = ticketsonSale ?? 0;
Console.Writeline(availabletickets);

#video 7 DataTypes Conversion in C#
Parse() and TryParse in C#
using System;

 
    class Program
    {
        static void Main()
        {
        //nullable types

        string value = "1234xya";
        int res = 0;

        bool  isconvert = int.TryParse(value,out res);
        int num = int.Parse(value);

        Console.WriteLine(isconvert);
        Console.WriteLine(num);


    }
}

Namespaces in C#
using System;
using ProjectA;

 
class program
{
     
    static void Main()
    {
       classA.Print();

    }
}


     namespace ProjectA
    {
    public class classA
    {
        public static void Print()

        {
            Console.WriteLine("Team A Print Method");
        }
     }
   }






    
  











