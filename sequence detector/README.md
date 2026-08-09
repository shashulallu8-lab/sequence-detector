# Verilog Sequence Detector – 1011

## 📌 Project Overview

This project implements a **1011 sequence detector** using Verilog HDL.

A sequence detector is a digital circuit that monitors a serial input stream and produces an output when a specific sequence of bits is detected.

In this project, the circuit detects:

```text
1011
```

The design uses a **Finite State Machine (FSM)** and supports **overlapping sequence detection**.

## 🎯 Objectives

* Design a sequence detector using Verilog HDL.
* Detect the binary sequence `1011`.
* Implement the detector using an FSM.
* Create a Verilog testbench.
* Simulate the design and verify the output.
* Upload the complete project to GitHub.

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub

## 📂 Project Structure

```text
verilog-sequence-detector/
│
├── README.md
├── sequence_detector.v
├── sequence_detector_tb.v
└── simulation/
    └── waveform.png
```

## 🔢 Sequence to Detect

The target sequence is:

```text
1011
```

When the input stream contains `1011`, the output `detected` becomes `1`.

Example:

```text
Input:     1 0 1 1
Detected:  0 0 0 1
```

## ⚙️ FSM States

The design contains four main states:

| State | Meaning          |
| ----- | ---------------- |
| S0    | No matching bits |
| S1    | Detected `1`     |
| S2    | Detected `10`    |
| S3    | Detected `101`   |

When the circuit receives the final `1` while in `S3`, the complete sequence `1011` has been detected.

## 🔄 Overlapping Detection

The detector supports overlapping sequences.

For example:

```text
Input:     1 0 1 1 0 1 1
             1011   1011
```

The FSM returns to the appropriate state after detection so another sequence can be detected without resetting the circuit.

## 📄 Files

### `sequence_detector.v`

Contains the main Verilog design and FSM implementation.

### `sequence_detector_tb.v`

Contains the testbench used to:

* Generate the clock
* Apply reset
* Send input sequences
* Monitor the detection output

### `simulation/waveform.png`

Contains the waveform generated during simulation.

## ▶️ Simulation Using Icarus Verilog

Install Icarus Verilog and GTKWave.

Compile the design:

```bash
iverilog -o sequence_detector_sim sequence_detector.v sequence_detector_tb.v
```

Run the simulation:

```bash
vvp sequence_detector_sim
```

To generate a VCD waveform, add `$dumpfile` and `$dumpvars` to the testbench:

```verilog
initial begin
    $dumpfile("sequence_detector.vcd");
    $dumpvars(0, sequence_detector_tb);
end
```

Then run:

```bash
iverilog -o sequence_detector_sim sequence_detector.v sequence_detector_tb.v
vvp sequence_detector_sim
```

Open the waveform:

```bash
gtkwave sequence_detector.vcd
```

## 🧪 Expected Result

When the input sequence is:

```text
1011
```

the `detected` output becomes:

```text
1
```

For example:

```text
Data In:   1  0  1  1
Detected:  0  0  0  1
```

## 📊 Simulation Verification

The testbench applies multiple input sequences and verifies that the detector produces a high output when `1011` occurs.

The waveform should show:

* `clk` – clock signal
* `reset` – reset signal
* `data_in` – serial input
* `detected` – sequence detection output

## 🚀 Future Improvements

Possible improvements include:

* Detecting different sequences such as `1101` or `1001`.
* Designing a parameterized sequence detector.
* Implementing a Moore FSM version.
* Adding automated pass/fail checking in the testbench.
* Testing longer random input streams.

## 👩‍💻 Author

**Durga Vyshu**

## 📜 License

This project is created for educational and academic purposes.
