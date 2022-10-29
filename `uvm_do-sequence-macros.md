## 'uvm_do sequence macros

**How to use 'uvm_do sequence macros**   
we saw that a sequence calls on the tasks using `start_item()` and `finish_item()`. you can avoid putting all these statements in your code by simply calling the UVM Sequence macros that are `uvm_do` or `uvm_do_with`. 
and At the completion time, these macros will be substituted with calls to `start_item()` and `finish_item()`   

There are primarily **7** types of UVM macros that can be executed in the default sequencer.  

1. **`uvm_do**
2. **`uvm_do_with**  
3. **`uvm_do_pri**  
4. **`uvm_do_pri_with**  
5. **`uvm_do_on** 
6. **`uvm_do_on_pri**
7. **`uvm_do_on_with** 
8. **`uvm_do_on_pri_with**  

* **`uvm_do**: Execute this sequence on the default sequencer with the item provided.   
  
 macros will identify if the argument provided is a sequence item and will call `start()` or `start_item()` accordingly. 

* **`uvm_do_with**: override any default constraints with inline values.   

* **`uvm_do_pri**: Execute based on the priority value, used when running multiple sequences simultaneously.  

* **`uvm_do_pri_with**: Execute based on priority and override default constraints with inline values.   

## diagram 
![Untitled Diagram drawio (17)](https://user-images.githubusercontent.com/106074838/198822456-f11557ac-b967-4fb6-937b-b82e9e0ba943.png)


      Figure. The above figure shows the 'uvm_do sequence macros 

* **Example**  


       class sequence1 extends uvm_sequence#(transaction);
        `uvm_object_utils(sequence1)

        function new(input string name="sequence1");
        super.new(name);
        endfunction

  
       virtual task pre_body();

       `uvm_info("SEQ1","Pre-Body",UVM_MEDIUM)
        endtask

        virtual task body();
        `uvm_info("SEQ1","Body",UVM_MEDIUM)
        repeat(1) begin
        `uvm_do(req)
        req.print();
        `uvm_do_with(req,{a==4;b==6;})
        req.print();
        `uvm_do_pri(req,5)
        req.print(uvm_default_table_printer);
        end
      endtask

      virtual task post_body();
        `uvm_info("SEQ1","Post-Body",UVM_MEDIUM)
      endtask

       endclass  
 

           Example.1 - uvm_do macros


In the above example, Here we were trying the uvm_do sequence macros method. In that code, we used only **uvm_do** and  **uvm_do_with** methods. 
then more code explanations just refer the example 1. (starting code). while using the **uvm_do** method we can't customize the code things. this is the main drawback of the uvm_do macros. 
and **uvm_do_with ** this work like an inline constraint method. 



**GitHub lab code link** :

**GitHub log code link** :   

* **output snap** 
![Untitled Diagram drawio (19)](https://user-images.githubusercontent.com/106074838/198849258-a557b6bf-126b-47e5-a7fd-5207a8baf06b.png)

           output.1 - output for uvm_do macros 

In the above output, we were using uvm_do macros to generate the sequence. And in that output first tree output is **uvm_do** which prints some random values and the second tree output is **uvm_do_with** 4 and 6 values only. 


***
 

  


