
_This section is useful for anyone who is delving into our code for specific information or who is interested in learning how our project works and the usage of each Verilog component/module.  If you are looking for specific Verilog tutorials, see the pages tab on the right and click on the one that you need._

<img src="https://raw.githubusercontent.com/MarkDannemiller/TTU-Lab1-BC5/main/Repo%20Images/Nautilus%20Code%20Module%20Breakdown.drawio.png" width=75%><img src="https://raw.githubusercontent.com/MarkDannemiller/TTU-Lab1-BC5/main/Repo%20Images/sources.JPG" width=24%>

\
\
In our repository under [main/Nautilus Code/Nautilus_L1.srcs/sources_1/new](https://github.com/MarkDannemiller/TTU-Lab1-BC5/tree/main/Nautilus%20Code/Nautilus_L1.srcs/sources_1/new) you will find the sources for our Nautilus platform.  These sources make up Nautilus's key components of the HDL design.  One key difference between Verilog and other languages is that it isn't considered "code" but instead an HDL (Hardware Description Language) design.  You are describing logic devices and how they interact with each other.  The Basys 3, which is an FPGA and not a microcontroller, does not have a processor on it or any traditional firmware like a microcontroller.  It can be configured to run any electrical circuit that you design for it.  The Basys board runs an implementation of your design which allows it to complete many parallel processes synchronously and asynchronously (in sync with a clock or as fast as the circuit can update its registers).\
\
Vivado, which is described in another section, is the Verilog software suite that allows us to write the HDL and generate a design for the Basys 3.  For the sake of these tutorials, I will refer to the Verilog as "HDL" and "code" (because semantics are dumb).

# Overview of the Modules

In Verilog, each module created in a .v file will be invokable in the other files.  When you view the sources for this project, each .v file contains one or several modules within it.  We tried to contain redundant modules inside the file of its parent module. For example,  the "IR Input" module is written in a file that also contains the "Morse Decoder" module that it needs to decode its signal.  See below:
```verilog

//The parent module
module IR_INPUT
#(parameter CLOCK_TO_MS = 100000)(

input enable,
input clk,
input IR_Pin,
output LED,
output reg[59:0] process_stream,
output reg overflow,
output wire dot_match,
output wire dash_match,
output morse_fallback,
output [3:0] value,
output morse_ready
);
...
endmodule

//A secondary module utilized by the parent
module MORSE_DECODER (input enable, input clk, input[59:0] bitstream, 
                      output reg ready, output reg fallback, output reg dot_match, output reg dash_match, 
                      output reg [3:0] out);
...
endmodule
```

If you need a good source for reading how modules work in Verilog, [here is one](https://www.chipverify.com/verilog/verilog-modules).  For this project, the modules and their files are all found in the Nautilus_L1.srcs folder, and you can reference the diagram above to see the hierarchy of which modules contain implementations of others.