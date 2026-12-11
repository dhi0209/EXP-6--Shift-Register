## Aim

To design and simulate a 4-bit Serial-In Parallel-Out (SIPO) Shift Register using Verilog HDL, compile and simulate it with Synopsys VCS, and verify the serial-to-parallel shifting waveform in Synopsys DVE.

## Apparatus / Software Required

*   Synopsys VCS (Verilog Compiler & Simulator)
*   Synopsys DVE (Discovery Visual Environment)
*   Linux Terminal & Vi / Text Editor

## Principle

A Serial-In Parallel-Out (SIPO) shift register accepts serial input data one bit per clock cycle and presents all stored bits simultaneously at its parallel output.

Operation Table:

rst | clk | sin | Q[3:0] | sout | Remark
--- | --- | --- | ------ | ---- | ------
1 | X | X | 0000 | 0 | Asynchronous Reset
0 | ↑ | 1 | 0001 | 0 | Shift left: 1 enters at Q[0], Q[3]=0
0 | ↑ | 0 | 0010 | 0 | Shift left: 0 enters at Q[0], Q[3]=0
0 | ↑ | 1 | 0101 | 0 | Shift left: 1 enters at Q[0], Q[3]=0
0 | ↑ | 1 | 1011 | 1 | Shift left: 1 enters at Q[0], Q[3]=1
0 | ↑ | 0 | 0110 | 0 | Shift left: 0 enters at Q[0], Q[3]=0
0 | ↑ | 1 | 1101 | 1 | Shift left: 1 enters at Q[0], Q[3]=1
0 | ↑ | 0 | 1010 | 1 | Shift left: 0 enters at Q[0], Q[3]=1
0 | ↑ | 1 | 0101 | 0 | Shift left: 1 enters at Q[0], Q[3]=0
0 | ↑ | 1 | 1011 | 1 | Shift left: 1 enters at Q[0], Q[3]=1
0 | ↑ | 0 | 0110 | 0 | Shift left: 0 enters at Q[0], Q[3]=0
0 | ↑ | 1 | 1101 | 1 | Shift left: 1 enters at Q[0], Q[3]=1
0 | ↑ | 1 | 1011 | 1 | Shift left: 1 enters at Q[0], Q[3]=1
0 | ↑ | 0 | 0110 | 0 | Shift left: 0 enters at Q[0], Q[3]=0
0 | ↑ | 0 | 1100 | 1 | Shift left: 0 enters at Q[0], Q[3]=1
0 | ↑ | 1 | 1001 | 1 | Shift left: 1 enters at Q[0], Q[3]=1
0 | ↑ | 1 | 0011 | 0 | Shift left: 1 enters at Q[0], Q[3]=0

## Theory

A shift register is a cascade of flip-flops sharing a common clock, where the output of one stage drives the input of the next. On each rising edge of clk, the existing bits in Q[2:0] move one position to the left (towards Q[3]), the new serial bit sin is loaded into Q[0], and the MSB Q[3] appears at sout.

When rst = 1, the asynchronous reset immediately clears Q to 4'b0000 regardless of the clock.

## Verilog Code — shift_reg.v

verilog
module shift_reg(
    input clk,
    input rst,
    input sin,
    output reg [3:0] Q,
    output sout
);
    always @(posedge clk or posedge rst) begin
        if (rst)
            Q <= 4'b0000;
        else
            Q <= {Q[2:0], sin};
    end

    assign sout = Q[3];
endmodule


## Verilog Testbench — tb.v

verilog
`timescale 1ns/1ps
module tb;
    reg clk;
    reg rst;
    reg sin;
    wire [3:0] Q;
    wire sout;

    shift_reg uut(.clk(clk), .rst(rst), .sin(sin), .Q(Q), .sout(sout));

    always #5 clk = ~clk;

    initial begin
        $dumpfile("shift_reg.vcd");
        $dumpvars(0, tb);
        clk = 0; rst = 1; sin = 0; #10;
        rst = 0;
        sin = 1; #10;
        sin = 0; #10;
        sin = 1; #10;
        sin = 1; #10;
        sin = 0; #10;
        sin = 1; #10;
        sin = 0; #10;
        sin = 1; #10;
        sin = 1; #10;
        sin = 0; #10;
        sin = 1; #10;
        sin = 1; #10;
        sin = 0; #10;
        sin = 0; #10;
        sin = 1; #10;
        sin = 1; #10;
        $finish;
    end
endmodule


## Procedure (Synopsys VCS & DVE)

STEP 1 — Create Design Files
bash
vi shift_reg.v
vi tb.v


STEP 2 — Load Synopsys Environment
bash
source ~/.cshrc


STEP 3 — Compile and Elaborate using VCS
bash
vcs -full64 -sverilog -debug_access+all shift_reg.v tb.v -o simv


STEP 4 — Run Simulation
bash
./simv


STEP 5 — Launch Synopsys DVE
bash
dve -full64 -vcd shift_reg.vcd &


STEP 6 — Waveform Observation in DVE

*   Add clk, rst, sin, Q[3:0], and sout to the waveform window.
*   Verify that on every rising edge of clk (with rst = 0), Q shifts left by one bit and sin enters at Q[0].
*   Verify that sout always equals Q[3], the bit that is about to be shifted out.
*   Confirm that Q resets to 4'b0000 immediately whenever rst = 1, independent of clk.

The waveform should agree with the operation table.

## Expected Result

The 4-bit SIPO Shift Register was realized using Verilog HDL, with the characteristic behaviour:

Q(next) = {Q[2:0], sin}

The design was compiled and simulated using Synopsys VCS, and the functionality was verified using DVE waveform analysis, matching the expected operation table.

## Output
<img width="1903" height="1005" alt="DE EXP-6 (2)" src="https://github.com/user-attachments/assets/2f392026-630f-43e6-a434-d6843151672d" />


## Viva-Voce Questions

*   What is a shift register, and what are its four basic types (SISO, SIPO, PISO, PIPO)?
*   How does a SIPO shift register differ from a PISO shift register?
*   How many clock pulses are required to fully load a 4-bit SIPO shift register with serial data?
*   How would you modify the design to shift right instead of left?
*   How would you convert this SIPO register into a Serial-In Serial-Out (SISO) register?
*   What is the purpose of the asynchronous reset in this design?
*   Why is a VCD file generated, and what does $dumpvars(0, tb) do?
*   How can a shift register be used to implement a ring counter or Johnson counter?
*   What is the difference between a shift register built from D flip-flops versus one described behaviourally in Verilog, in terms of simulation versus synthesis?

## Result

Thus, the 4-bit Serial-In Parallel-Out Shift Register was designed, implemented using Verilog HDL, successfully simulated using Synopsys VCS, and verified using Synopsys DVE.
