
1.How to call function inside a task ? giving example with code.  

Normally task can be a call function inside the task.    
but calling task inside the function is not possible because task have delay elements and function not have any delay elements but wall clock as there.    
using the fork and join in inside the function to call the task is possible.  

Please refer the below code for better understanding.  
 
`module test;`  
`initial`    
  `repeat(4)`  
`begin`  
  `#3 void'(function_sum);`  
`end`  

`//declaring function and function name is function_sum`    
  `function function_sum;`    
    `$display($time, "\t function");`  
`using fork and join inside the function`  
`fork` 
    `task_sum;`
  `join`
  `endfunction`  

`//declaring task and task name is task_sum `   
  `task task_sum;`    
    `$display($time,"\t task");`   
  `endtask`  

  `endmodule`  

 The below figure shows the output of calling function inside a task.  
![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/106074838/188263587-ca78385f-ccbc-4a7b-8a2f-5084f2aea67e.png)  

The above screenshot is telling calling a task inside a function. 
in inside function we calling task  by using fork-join process.
Note: Before calling the task inside function, we have check the delay elements inside task if no delay elements are there than only we can call the task inside function. if delay is there in inside the task is not possible to call the task in inside function.      



2.What is the output of x= 2 using repeat loop ?  
In the repeat loop is used for repeating statements or operations for a fixed number of times.  
but here initially they give the value and value is 2     
Statements will be repeat 2 times and 2 value will be incrementing to 3.     

Please refer the below code for better understanding.  

`module test;`    
  `int x=2;`      
  `initial begin`      
     `$display("output of repeat(x=2) is ");`     
    `repeat(x)`     
    `begin`    
      `$display("The value of x is %0d", x);`   
      `x++;`  
    `end`    
  `$display("---------------------");`  
  `end`  
 
`endmodule`   

The below figure shows the output of Repeat loop.  
![Untitled Diagram drawio (4)](https://user-images.githubusercontent.com/106074838/188260448-466387c0-54b6-4767-b421-9bb4b83d0a9e.png)  







