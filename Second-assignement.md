# Multi-Threading in Operating Systems : <br>

## Abstract : <br>
What is Multi-threading in operating system ? 

![What is multi threading](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/What-is-multithreading.jpg)

## Introduction : <br>
I will talk about Multi threading in operating systems , how it operates  , what are the advantages and disadvantages of Multi threading, Difference between Multi and single threading And What are the types of Multi-threading.

### What is Multi-threading in operating system ? :
Multi-threading is close to multitasking but it have an Added option which it enables to the Central Proccesing unit (cpu) the processing of different tasks at the same time , Multithreaded operating system run various background tasks <br>

### How Multi-threading Operates ? :
It can run more than one thread at the moment , in a multicore computer or machine , two threads can run akin doing double the work a single thread. <br>

### Advantages of Multi-threading :
If cache missed in one of the threads , the other thread can take over and finish the work  and can cause to a fast execution in the machine and that's one of the best advantages of Multi-threading permetting the machine to work with a high performance and avoid crashes or cash misses. <br>

### Disadvantages of Multi-threading : 
Anything have advantages and disadvantages and the disdvantage of Multi-threading is you can face a diffuculty writting your code , the multithreaded applications are hard to write , also it's hard to debugg , and it's hard to manage concurrency. <br>

### This Picture shows the difference between Multi and single threading : <br>
![Difference between Multi and single Threading ](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/4_01_ThreadDiagram.jpg)

And this picture explain how A multi threading can run three task at the same times while single threading run it once at a time <br>
 
### Types of multi threading : 

There's Three type of Multi-threading  : 

First one is many to many : It means that in this model we have multiple threads to same level of kernel threads. and the advantage of this model is if one thread is  blocked  , the machine order other thread to work  and the system does not lag or block when one thread crash. <br>

![A picture that show what is the first type](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/First%20type.jpg)

The second type is  Many to one  and it means that we have multiple threads that draw their way  to one kernel and then when a thread make a blocking call the entire process is blocked because we only have one kernel and one thread that is available at a time so multi-htreads can't acces the Multi processor at the same time . <br>

![A picture of the second type](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/seconf.jpg)

The third type is  One to one model  and in this type multi threads can work on a multi processor and the only problem with this thread is when a tread is created  the corresponding kernel is needed. <br>

![this pictures show the third type ](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/thir.jpg)

## Methodology:
I researched how Multi-threading works and how it operate in a machine , and that there's different types of multi threading that differ one of the other and also differ from the way they operate , many to many , many to one , one to one multi threading. <br>

## Result : 
Found the way to run multiple tasks at the same time without crashes and the way is the use Multi-threading instead of using a single threading method because it allow multiple threads to find their way to the kernel and to run without any problems.

![Multi threading](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/1_KZYlc0wj2E3w-YiAbfYTnQ.png)

##  Conclusion : 
Multi threading is better than single threading because it allow you to run multiple threads at the same moment while single threading only allow the one thread at a time and can crash if there's more than one thread. <br>

## Future Works : 
try to found the way to use single-threading without crashes like the crashes that happens in the second type of multi-threading which is Many to one threading where Multiple Threads find their way to one kernel and crashes the whole process. <br>

![threads in python](https://github.com/id4516/Secondproject/blob/master/Assignment%20%232/Documentation/threads-multithreading-in-python-edureka-528x274.png)

## References :
“Multithreading (Computer Architecture).” Wikipedia, Wikimedia Foundation, 29 Sept. 2020, en.wikipedia.org/wiki/Multithreading_(computer_architecture). 
“Multi Threading Models in Process Management.” GeeksforGeeks, 16 Aug. 2019, www.geeksforgeeks.org/multi-threading-models-in-process-management/. 

