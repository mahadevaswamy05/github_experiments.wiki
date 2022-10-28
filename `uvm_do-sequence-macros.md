How to use 'uvm_do sequence macros   
we saw that a sequence calls on the tasks using `start_item()` and `finish_item()`. you can avoid putting all these statements in your code by simply calling the UVM Sequence macros that are `uvm_do` or `uvm_do_with`. 
and At the completion time, these macros will be substituted with calls to `start_item()` and `finish_item()`   

There are primarily **4** types of UVM macros that can be executed in the default sequencer.  


