# MPMC SKILL ASSESMENT 2

# AIM

# To write an assembly language program in 8051 to generate a 100 ms delay using Timer 1 in Mode 2 (8-bit auto-reload mode) and toggle Port 2.5 continuously.

# APPARATUS REQUIRE
+ Personal Computer

+ Keil Keil µVision

# THEORY
  The 8051 microcontroller has two timers, Timer 0 and Timer 1, used for delay generation and event counting. In Mode 2 (8-bit auto-reload mode), the timer automatically reloads a preset value from TH1 after each overflow, making it suitable for continuous delay generation.

  In this program, Timer 1 is configured in Mode 2 to generate a 100 ms delay. After each delay, Port 2.5 is toggled, producing a continuous square waveform output.

# ALGORITHM

1.Start the program.

2.Initialize Port 2 by sending 00H to it.

3.Toggle the bit P2.5 to change its state (from 0 to 1 or 1 to 0).

4.Call the delay subroutine to create a time delay.

5.Return from the delay subroutine.

6.Repeat the toggle and delay continuously to generate a square waveform on P2.5.

7.Stop.

# PROGRAM
```
ORG 0000H

MAIN:
    MOV P2, #00H      ; clear port 2
LOOP:
    CPL P2.5          ; toggle P2.5
    ACALL DELAY       ; delay for visible time
    SJMP LOOP         ; repeat forever

DELAY:
    MOV R7, #200
D1: MOV R6, #255
D2: MOV R5, #255
D3: DJNZ R5, D3
    DJNZ R6, D2
    DJNZ R7, D1
    RET

END
```
# OUTPUT

<img width="1000" height="500" alt="Screenshot 2025-10-28 210053" src="https://github.com/user-attachments/assets/5dc957f2-f015-46d7-a6e3-d089dcf793c5" />


# RESULT

Thus the program to execute assembly language program in 8051 to generate a 100 ms delay using Timer 1 in Mode 2 and toggle Port 2.5 continuously is executed and the output was shown.


