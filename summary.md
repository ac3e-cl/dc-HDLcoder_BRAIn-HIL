here's some details:

- the system that i want to teach how to implement is a boost converter. this system will be implemented in verilog on a particular real time control platform, called BRAIn, that contains a DSP device and an FPGA that works as its slave.
- i'm using the following matlab/simulink tools: simulink, simscape, simscape hdl workflow advisor, hdl coder, and hdl verifier.
- this will be an implementation that focuses on performance and optimization rather than precision and accuracy, since the FPGA on BRAIn is low-end and has a clock of 100MHz. thus, it will do things like work with fixed-point rather than floating point, and use extensive pipelining to make sure it meets timing constraints.
- since for the BRAIn platform it's important to communicate the DSP and the FPGA, and the FPGA modules are controlled through the DSP with C code, the Vivado project for BRAIn has an EMIF module that defines the addresses for inputs/outputs of these modules. 

a brief summary of the process:
1. build your system using simscape for simulink. whichever inputs and outputs you wish to monitor and control should be linked to "simulink-to-physical_signal" (and viceversa) blocks.
2. run a simulation to make sure your system works properly.
3. run the "simscape hdl workflow advisor" tool (sschdl) to convert the simscape model into a simulink system that the HDL coder add-on can actually parse. here is where you choose your word resolution for fixed-point data, usually at 16-bits.
4. make sure your new post-sschdl system still works properly by running a behavioural simulation again; if it doesn't match, it's likely that the word resolution was too low, in which case it's recommended to increase it by 8-bits until the behaviour is as expected again.
5. once the converted simulink system works as intended, set the target device (in my case, it's the xc7a35t-2fgg484 fpga) and clock (in my case, 100MHz) so that the hdl coder tool can take those into consideration when determining how to implement sequential and combinational logic.
6. for estimating critical path, disable code generation, enable the "generate high-level critical timing path report" option, and then run the tool. using the clock and target device from previous steps it'll try to estimate if timing constraints are met. if there are issues, refer to [page] for a guide on how to fix timing issues.
7. once there are no more problems with the design, enable code generation and run the tool. you can select the target language (verilog, systemverilog, vhdl).
8. here you can use HDL verifier to once more make sure the model works as intended. i wrote a small guide on how to do this as well. the tool will generate a vivado waveforms simulation. at this point you can be sure the module works properly.
9. once everything's in order, insert the module into the top module of the BRAIn project and flash the FPGA memory.
10. test behaviour writing C code for the BRAIn platform.