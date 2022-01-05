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





