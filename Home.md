# A 16-bit Floating-point Adder and Testbench
## _Dr. Oluseye Akomolede_
## Introduction
This work showcases a 16-bit floating-point adder. The purpose of this project is to demonstrate my skills using VHDL and System Verilog. The adder module is an old design and is part of a much larger matrix multiplication module; it’s coded in VHDL and the accompanying testbench code is written in System Verilog. The testbench methodology follows the VMM methodology. Future works will incorporate UVM concepts. 
I picked this module because it’s an intermediate-level design with some state-machine code that shows a decent amount of competency with VHDL and its underlying concepts, while also allowing me to fully exercise the full features of the testbench code. This, along with my other projects, are simply meant as a showcase for prospective employers. In this document, I will describe the floating-point adder, the testbench code, and then briefly discuss future projects.

## The Device Under Test
The device under test is the 16-bit floating-point adder. It uses the bfloat16 numerical precision standard with 1 sign bit, 8 exponent bits, and 7 mantissa bits and has been developed to serve as a key component for matrix multiplication on board an FPGA. All work in this project was conducted using Xilinx Vivado, and this work has been implemented on several FPGA devices, including the Arty A7 100T development board and the Zynq Ultrascale+ MPSoC board. 
 
![image](https://github.com/oluseye-akomolede/fp_adder_testbench_main/assets/166067232/fe36e241-736c-49e1-906d-ffc8d4c305e0)

The device uses an AXI-like interface. The a and b _valid signals are asserted along with the 16-bit a and b _data fields when a and b _ready are asserted high by the device to perform an addition operation. i_clk and i_rst are the clocking and reset pins. The device is active high. To obtain output from the device, the user must assert the r_ready signal. The internal state logic of the device will then assert the r_valid and r_data signals, providing the output for one clock pulse before the adder returns to its idle state. This design is fully exercised by the System Verilog testbench code, which is detailed below.

## The Test bench
![image](https://github.com/oluseye-akomolede/fp_adder_testbench_main/assets/166067232/60881d14-0a3a-415c-b135-a721d403559b)

The testbench is comprised of the modules depicted above. A full breakdown of each module and its role within the testbench is beyond the scope of this writeup, but the general operation of the testbench can be summarized as thus: the testbench consists of a generator, which creates randomized transactions that are sent to the driver. The driver utilizes these transactions to drive the pins on the DUT and uses callbacks to communicate with the scoreboard. The DUT performs its corresponding actions and outputs its results. The monitor reads the results from the DUT and uses callbacks to communicate with the scoreboard. The checker and scoreboard’s functionality are combined, and the errors are detected based off what the monitor records vs the expected result. The randomized inputs created by the generator are logged as part of the functional coverage of the testbench, and that information is used to determine whether the testing methodology is adequate.

Further tests can be constructed by extending the different classes of the test bench. The reader should refer to the code within this repository to determine which classes would be best suited for that task. The method by which this test bench was designed allows for the rapid production of new test benches for different projects with maximum code reuse. This overall shortens development time. The testbench code is also flexible and robust, allowing the user to tune their tests to whatever the project dictates.

## Conclusions and Future Work
This project serves as a basic introduction to my skillset. As time advances, I will upload even more works to my GitHub page, so be sure to check back from time to time to see my latest works!

