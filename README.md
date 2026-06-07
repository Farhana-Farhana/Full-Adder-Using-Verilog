# 1-Bit Full Adder Using Verilog

This project implements a 1-bit Full Adder using Verilog HDL and verifies its functionality through behavioral simulation in Xilinx Vivado.

A Full Adder is a combinational circuit that adds three binary inputs:

- A
- B
- Cin (Carry Input)

and produces:

- Sum
- Cout (Carry Output)

---

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

---

## Logic Equations

### Sum

Sum is generated using XOR operation:

```text
Sum = A ⊕ B ⊕ Cin
```

### Carry Output

Carry is generated using:

```text
Cout = AB + BCin + ACin
```

---

## Tools Used

- Verilog HDL
- Xilinx Vivado
- Behavioral Simulation

---

## Project Files

| File | Description |
|--------|------------|
| fa.v | Full Adder design |
| fa_tb.v | Testbench |
| waveform.png | Simulation waveform |

---

## Verilog Design Code

```verilog
module fa(
    input A,
    input B,
    input Cin,
    output Sum,
    output Cout
);

assign Sum  = A ^ B ^ Cin;
assign Cout = (A & B) | (B & Cin) | (A & Cin);

endmodule
```

---

## Testbench

```verilog
`timescale 1ns / 1ps

module fa_tb;

reg A;
reg B;
reg Cin;

wire Sum;
wire Cout;

fa uut(
    .A(A),
    .B(B),
    .Cin(Cin),
    .Sum(Sum),
    .Cout(Cout)
);

initial begin

    A=0; B=0; Cin=0; #10;
    A=0; B=0; Cin=1; #10;
    A=0; B=1; Cin=0; #10;
    A=0; B=1; Cin=1; #10;
    A=1; B=0; Cin=0; #10;
    A=1; B=0; Cin=1; #10;
    A=1; B=1; Cin=0; #10;
    A=1; B=1; Cin=1; #10;

    $finish;

end

endmodule
```

---

## Simulation Waveform

![Waveform](waveform.png)

## Simulation Waveform

![Waveform](waveform.png)

---

## Output Explanation

### Case 1

Inputs:

```text
A=0 B=0 Cin=0
```

Output:

```text
Sum=0 Cout=0
```

---

### Case 2

Inputs:

```text
A=0 B=0 Cin=1
```

Output:

```text
Sum=1 Cout=0
```

---

### Case 3

Inputs:

```text
A=0 B=1 Cin=0
```

Output:

```text
Sum=1 Cout=0
```

---

### Case 4

Inputs:

```text
A=0 B=1 Cin=1
```

Output:

```text
Sum=0 Cout=1
```

---

### Case 5

Inputs:

```text
A=1 B=0 Cin=0
```

Output:

```text
Sum=1 Cout=0
```

---

### Case 6

Inputs:

```text
A=1 B=0 Cin=1
```

Output:

```text
Sum=0 Cout=1
```

---

### Case 7

Inputs:

```text
A=1 B=1 Cin=0
```

Output:

```text
Sum=0 Cout=1
```

---

### Case 8

Inputs:

```text
A=1 B=1 Cin=1
```

Output:

```text
Sum=1 Cout=1
```

---

## Conclusion

The simulation results verify that the Full Adder correctly performs binary addition of three input bits and generates the appropriate Sum and Carry outputs for all possible input combinations.

---

## Author

Farhana N S
