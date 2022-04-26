# Simple testbenches and basics
The following will demonstrate to create a simple testbench for a 2x1 mux. 

## Initial Setup
Verilog uses metric-less time literals (e.g. #20), which requires this extra timescale information for the simulator to work. 
* The first value is time unit (e.g. for 1 ns, #20 = 20 ns)
* The second value is the precision for rounding: 
* * e.g. for 1ns/1ns, #0.42 = 0 ns.
For 1ns/1ns, #0.65 = 1ns.
[Click the following for more detail](https://www.chipverify.com/verilog/verilog-timescale)
First, we set the timescale:
```
`timescale 1 ns/10 ps // 1 ns time unit, 10 ps precision
```
The testbench is just a module with no I/O, so we instantiate it as such:
```
module mux2x1_tb;
```
Next, declare local logic for I/O. It is suggested using the same name as the module's I/O when possible to simplify the port connections:
```
   logic in0, in1, sel, out;
```
Create a variable to store the correct output for comparison:
```
   logic correct_out;           
``` 
We then define a period of time between tests. Uses specified timescale (ns):
```
   localparam period = 20;
```   
The following nstantiates the module we want to test. The typical SV naming convention is `DUT` for _design under test_.
```
   mux2x1 DUT (.*);
```
When we print messages later on, we will want to display the time. If we don't specify the format, the time won't have any units, and we won't be able to move the cursor to a message in a simulator GUI. In this example, we set the time units to nanosecond scale:
[Click Here for Formatting](https://www.chipverify.com/verilog/verilog-timeformat)
```
        $timeformat(-9, 0, " ns");
```
## Generating a clock


Generating a clock with a 10ns period (timescale is 1ns). We do this initial block with an infinite loop because we will later use a disable statement, which is similar to a break statement. The disable will move execution to the end of the initial block, which breaks the loop:
```
   initial begin : generate_clock
      clk = 1'b0;
      while(1)
        #5 clk = !clk;
   end
```
After we run our tests, we disable the other initial blocks so that the simulation terminates:
```
      disable generate_clock;
```
## Driving Inputs
Now that we know how to setup a testbench, we need to drive our inputs and perform some tests. 
The following is an example of a testbench for a register. First, we create an initial begin to drive the inputs:
```
   initial begin : drive_inputs
      $timeformat(-9, 0, " ns");
```
Next we create a reset condition and wait for 5 cycles:
```
      rst <= 1'b1;
      in <= '0;      
      en <= 1'b0;

      for (int i=0; i < 5; i++)
        @(posedge clk);
```
Clear the reset on the negative edge of the clock and wait until the next `posedge`:
```
      @(negedge clk);
      rst <= 1'b0;
      @(posedge clk);
```
Now that we took care of the initial reset, we can generate `NUM_TESTS` random inputs, once per cycle:
```
      for (int i=0; i < NUM_TESTS; i++) begin    
         in <= $random;
         en <= $random;
```
Instead of having one process write some signals, and other process write other signals, we should just have one process write and one process read, and make sure to write using non-blocking assignments:
```
         prev_en <= en;
         prev_in <= in;
         prev_out <= out;
         @(posedge clk);
      end
```
Now we disable the other initial blocks so that the simulation terminates:
```
      disable generate_clock;
      disable check_output;
      
      $display("Tests completed.");
   end 
```
## Checking Output
Since we are tracking the previous values, we can just directly compare the output to those values. This is a much cleaner strategy than waiting for the output to change. Basically, instead of preserving values, waiting for output to change, and then comparing, we just save previous values and compare with the current output value. This way, we are always checking outputs on the rising edge.
```
   always begin : check_output
      @(posedge clk);
```                
If enable was asserted, out should be equal to the previous in:
```
      if (prev_en && prev_in != out)
        $display("ERROR (time %0t): out = %d instead of %d.", $time, out, prev_in);
```
If enable wasn't asserted, the output shouldn't change:
```
      if (!prev_en && out != prev_out)
        $display("ERROR (time %0t): out = %d instead of %d.", $time, out, prev_out);     
   end // end always block
endmodule
```
## Assertions

### Immediate Assertions
Immediate assertions are procedural statements mainly used in simulation. 
```  
if (A == B) ...  // Simply checks if A equals B
  assert (A == B); // Asserts that A equals B; if not, an error is generated 
 ```
 You can include a message with the statement. 
 
 Pass Statement:
 ``` 
 assert (A == B) $display ("OK. A equals B");
 ```
 Fail Statement:
 ``` 
 assert (A == B) $display ("OK. A equals B");
    else $error("It's gone wrong");
 ```
 ### Concurrent Assertions
 Let's say we want the behavior of our design to behave as such:
 "The done signal should be cleared at least 2 cycles after the go signal is asserted"
 
 Properties are built using sequences. For example,
 ```
 assert property (@(posedge clk) go |-> ##[1:2] !done);
 ```
 where `go` is a simple sequence (boolean) and `##[1:2] !done` means that `done` is false on the next clock, the following clock, or both. `|->` is the implication operator, so this assertion checks that whenever go asserted, done must be cleared on the next clock, or the following clock. 
 
This assertion is only checked when a rising clock edge have occurred, so go and done are sampled on the rising edge of clock. 

### Implication
The implication construct (`|->`) allows a user to monitor sequences based on satisfying some criteria, e.g. attach a precondition to a sequence and evaluate the sequence only if the condition is successful. The left-hand side operand of the implication is called the antecedent sequence expression, while the right-hand side is called the consequent sequence expression.

If there is no match of the antecedent sequence expression, implication succeeds vacuously by returning true. If there is a match, for each successful match of the antecedent sequence expression, the consequent sequence expression is separately evaluated, beginning at the end point of the match.

There are two forms of implication: overlapped using operator `|->`, and non-overlapped using operator `|=>`.

For overlapped implication, if there is a match for the antecedent sequence expression, then the first element of the consequent sequence expression is evaluated on the same clock tick.

For non-overlapped implication, the first element of the consequent sequence expression
is evaluated on the next clock tick.

### Properties and Sequences
Complex properties can be built using sequences, and both properties and sequences can be declared separately. 
```
  sequence request
    Req;
  endsequence

  sequence acknowledge
    ##[1:2] Ack;
  endsequence

  property handshake;
    @(posedge Clock) request |-> acknowledge;
  endproperty

  assert property (handshake);
```

### disable iff

`disable iff` disables the property if the expression it is checking is active. This is normally used for reset checking and if reset is active, then property is disabled. 
``` 
assert property (@(posedge clk) disable iff (rst) in |=> out);
```
This property checks (on a rising `clk`) that if in is asserted, then `out` should be asserted on the next cycle - the property is disabled if `rst` is asserted. 

#### Assertion Techniques

##### Testing a Flip Flop
```
   // checks that out is asserted one cycle after enable is asserted, and also one cycle after in is asserted
   assert property(@(posedge clk) disable iff (rst) en |=> out == $past(in,1));

   // Here we check to make sure that the output doesn't change when the enable
   // isn't asserted. We can either do this by using the $past function to check
   // the output on the previous cycle, or by using the $stable function, which
   // is semantically equivalent.
   assert property(@(posedge clk) disable iff (rst) !en |=> out == $past(out,1));
   assert property(@(posedge clk) disable iff (rst) !en |=> $stable(out));

   // The always block from the previous testbench can be simplified to this:
   always @(rst) #1 assert(out == 1'b0);  
```
#### Testing a synchronous Reset on a flip flop
```
assert property (@(posedge clk) rst |=> !out);
```
#### Testing an asynchronous reset
```
always @(rst) #1 assert(!out);
```
## Coverage
In order to monitor sequences and other behavioral aspects, cover property statements can be used. 
### Cover Properties
For example, let's say we hae an adder. We would like to check that there was at least one test where there was a carry in, and at least one test that generated a carry out:
```
   cp_carry_in : cover property (@(posedge clk) carry_in);
   cp_carry_out : cover property (@(posedge clk) carry_out);
   ```
Here we check to make sure that both inputs were 0 at some point:
```
   cp_in0_eq_0 : cover property (@(posedge clk) in0 == 0);
   cp_in1_eq_0 : cover property (@(posedge clk) in1 == 0);
```
Here we check to make sure both inputs are tested with their maximum amounts. To get the maximum amount, we use the replication operator:
```
   cp_in0_max : cover property (@(posedge clk) in0 == {WIDTH{1'b1}});
   cp_in1_max : cover property (@(posedge clk) in1 == {WIDTH{1'b1}});
```
### Covergroups and Coverpoints
Properties work well for specific properties, but they don't easily give much information about the range of values tested. Covergroups and points provide a convenient construct for such coverage. 

In this example, we have an adder of WIDTH bits where we will use a covergroup that will test coverage of different possible values, sampled on a rising clock edge.
```
  covergroup cg @(posedge clk);
```
Coverpoints specify variables (or other cover points) that should be sampled. By default, each coverpoint will have all its possible values divided up into at most 64 bins. For these two variables, there are only two possible values, so there will be a bin for `1'b0` occurrences and a bin for `1'b1`: occurrences.
```
      cin : coverpoint carry_in;
      cout : coverpoint carry_out;
```      
This following will similarly track values of in0 and in1, but since these will have far more values for any reasonable WIDTH parameter, most situations will divide up all the values into 64 bins, and track occurrences of values that fall into each bin:
```
      in0_bin : coverpoint in0;
      in1_bin : coverpoint in1;
```
If you want more (or fewer) bins, you can use the `option.auto_bin_max` parameter. For example, the following will do coverage of all possible in0 values by creating a separate bin for each possible value. NOTE: using this strategy for any significant `WIDTH` will run out of memory: 
```
      in0_complete : coverpoint in0 {option.auto_bin_max = 2**WIDTH;}
```
### Cross Coverage
The following are two ways of checking all possible combinations of in0 andin1, either by coverpoint name, or variable name. This technique is called cross coverage.

For this cross, we are crossing existing coverpoints. Because each of those points most likely has 64 bins, the cross coverage will have 64*64 = 4096 bins. Because this testbench is only performing 1000 random tests, it is impossible for us to achieve 100% coverage here:
```
      in0_cross_in1 : cross in0_bin, in1_bin;
```
Here we perform a cross of all the input values. It appears that these inputs are binned first before being crossed, which makes this cross equivalent to the previous one:
```
      in0_cross_in1_2 : cross in0, in1;     
```
# Advanced Testbench Techniques
## Reference Queue
This example uses a localparam in the module declaration:
```
   localparam logic [WIDTH-1:0] RESET_VALUE = '0; 
```
Example code:
```
   // A queue is similar to an unpacked array, but is declared with a $ for
   // the range.
   logic [WIDTH-1:0] reference_queue[$];
   
   always_ff @(posedge clk or posedge rst)
     if (rst) begin
        reference_queue = {};
        for (int i=0; i < CYCLES; i++) reference_queue = {reference_queue, RESET_VALUE};
     end
     else if (en) begin
        // Update the queue by popping the front and pushing the new input.
        reference_queue = {reference_queue[1:$], in};
     end
     
   // The output should simply always be the front of the reference queue.
   // IMPORTANT: In previous examples, we saw race conditions being caused by
   // one process writing with blocking assignments, and another process reading
   // those values. There is no race condition here because an assert property
   // always samples the "preponed" values of the referenced signals. In other
   // words, you can think of the sampled values as the ones before the
   // simulator updates anything on a clock edge. Alternatively, you can think
   // of the values as the ones just before the posedge of the clock.
   // Interestingly, this means that any reference to the clock here will always
   // be 0, because the clock is always 0 right before a rising clock edge.
   assert property(@(posedge clk) out == reference_queue[0]);
```
The above replicates a delay module, which imitates a shift register inside of a delay. 

## Tagging and Serving
The following example is using Tagging and Serving so we can track the writes, so when a read occurs, we can find out which write corresponds to a read. This example corresponds to the write and reads that occur within a fifo:
```
  assert property (@(posedge clk) DUT.valid_wr |-> !full);
   assert property (@(posedge clk) DUT.valid_rd |-> !empty);

   int tag=0, serving=0;   
   function void inc_tag();
      tag = tag + 1'b1;
   endfunction
   
   function void inc_serving();
      serving = serving + 1'b1; 
   endfunction
```    
The following example says, when there is a valid write, we are going to store the current tag value (local wr_tag), increments the tag, saves the write data into the local data variable, it then checks for the first_match within a sequence of indefinite amount of time, that there is a valid read that corresponds to the write tag. It then increments the serving, waits one cycle, and then it verifies the read data. 

```
   property check_output;
      int wr_tag;
      logic [WIDTH-1:0] data;
     
    
      @(posedge clk) (wr_en && !full, wr_tag=tag, inc_tag(), data=wr_data) |-> first_match(##[1:$] (rd_en && !empty && serving==wr_tag, inc_serving())) ##1 rd_data==data;
   endproperty
            
   ap_check_output : assert property (check_output);
   
```
## Reference Queue on a FIFO
This is the same example as the previous queue, but with a FIFO. 
```
   assert property (@(posedge clk) DUT.valid_wr |-> !full);
   assert property (@(posedge clk) DUT.valid_rd |-> !empty);

   logic [WIDTH-1:0] correct_rd_data;   
   logic [WIDTH-1:0] reference[$];

   // Imitate the functionality of the FIFO with a queue
   always_ff @(posedge clk or posedge rst)
     if (rst) begin
        reference = {};
     end
     else begin
     
         // save to a variable so we can see what is happening within the queue
        correct_rd_data = reference[0];       
        
        // Pop the front element on a valid read
        if (rd_en && !empty) begin
           reference = reference[1:$];
        end

        // Push the write data on a valid write.
        if (wr_en && !full) begin
           reference = {reference, wr_data};
        end    
      end
   
   assert property(@(posedge clk) rd_en && !empty |=> rd_data == correct_rd_data); 
   ```