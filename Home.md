Welcome to the BAE305-SP25-Lab2 wiki!
# Lab 2 - For Good Measure

Jillian Fortwengler and Lauren Kargas

2/10/2025
## Introduction
In this lab, we analyzed three basic circuit laws: Kirchhoff's voltage law (KVL), Kirchhoff's current law (KCL), and Ohm's Law. These laws were evaluated further using Thevenin's and Norton's superposition theorems. The voltage and currents were measured on a simple soldered series circuit and a parallel circuit. The measured values, using the Digital Multimeter, were compared to the calculated KCL and KVL values. The main purpose of this lab was to confirm the validity of these laws. 
## Methods
### Components and Instruments required:
*  A Digital Multimeter
*  A DC Power supply
*  Safety glasses
*  A Soldering station
*  A small piece of solder
*  Solder protoboard
*  Resistors: 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ
### Part 1 - Series circuit
Ensuring all resistors read correct values (measured and verified shown in Table 1), solder a series circuit on the solder protoboard following the Figure 1 schematic. Once the circuit is soldered correctly, set the DC power supply to 10VDC and connect the power source to the circuit. Measure the voltage drop across each resistor using the DMM (recorded in Table 2). Measure and record the current in the circuit after changing the settings on the DMM (shown in Table 3). 

![image](https://github.com/user-attachments/assets/e13350ab-2ad9-4727-8e57-4f859c7f3660)
### Part 2 - Parallel circuit
Verify resistor values using the DMM before building this circuit (Table 4). The parallel circuit will be made on the breadboard (no soldering) following Figure 2 schematic. Verify DCPS is between 11.9V and 12.1V. Measure and record the current through the resistors by placing the DMM in series within the circuit (Table 5). 

![image](https://github.com/user-attachments/assets/8d19d7fa-7e44-4cb1-a818-3e6732524b66)

![image](https://github.com/user-attachments/assets/99c4e51a-4109-4818-9110-b77141fc2cf7)

### KVL
Measure and record the voltage across the resistors in the circuit after checking the DMM settings (Table 6). After measuring, calculate the voltage using Ohm's Law (V=IR) and record these values in the same table for comparison. 

### Thevenin and Norton
Using Thevenin's Theorem, calculate the Thevenin Voltage, Norton resistance, and the Thevenin/Norton resistance. Remove resistor 5 from the circuit and measure the voltage across resistor 4 which is the Thevenin voltage. Record this value in Table 7. Use the DMM (in DC current mode) to short circuit resistor 4 by attaching it to its terminals. The Norton current can be measured after the short circuit. Record this value in Table 7. Replace the DCPS leads with one wire connecting R1 to R3 or R4. Change the settings of the DMM to measure the equivalent resistance and record this value in Table 7. 

## Results
Using the DMM, the resistors for the series circuit were measured and verified. 
![image](https://github.com/user-attachments/assets/5ec3be47-24db-4b56-9492-acfb5cb79186)

Using the DMM in parallel, the voltage drop across each resistor was measured.

![image](https://github.com/user-attachments/assets/9125e068-a228-42bd-8546-1c1b62e75566)

Using the DMM in series, the current in each resistor was measured. The current is the same across each resistor. 
![image](https://github.com/user-attachments/assets/7af2b68b-992f-4d34-85f3-6c2eff832f24)

Using the DMM, resistor values were measured and verified for the parallel circuit.  
![image](https://github.com/user-attachments/assets/7abca8bc-93aa-462e-9291-c82c344e89d7)

Using the DMM in series, the current was measured across the resistors in the parallel circuit.

![image](https://github.com/user-attachments/assets/3fb6bd9b-5fdb-43d8-9717-94b70c740c61)

Using the DMM in parallel, the voltage across the resistors in the circuit were measured. The voltages were calculated to verify these values using Ohm's Law, V=IR. 

![image](https://github.com/user-attachments/assets/7ed086e8-1439-4194-881e-ce00ec92bdf4)

Measure and calculate the Thevenin Voltage, Thevenin Current, and Norton Voltage. 
![image](https://github.com/user-attachments/assets/6aeb3452-31df-4fbb-a3c7-3fca68e881ca)

## Discussion
**Discussion Question 1:** Are the measured currents in agreement with Kirchoff's Current law? 
Yes, the measured currents are in agreement with Kirchoff's Current law, which states that all supplementary currents must sum up to I1. We verified this by setting I1 (1.82mA) equal to the three supplementary voltages summed together (0.18mA + 0.016 mA + 1.6mA). When added, the difference was 0.024. The nonzero value can be chalked up to machine or operator error, but the measurements follow Kirchoff's Current Law. 

**Discussion Question 2:** Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law?
Not only are the values in similar ranges of one another, the values are also in agreement with Kirchoff's Voltage law. The small difference in voltage after the values are summed can be chalked up to operator or machinery error. 

**Discussion Question 3:** Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated?
![IMG_934C9D26F907-1](https://github.com/user-attachments/assets/1caa226b-970d-4f42-8958-682f25dab7e2)
The total power is the sum of the power dissipated by each resistor - according to the calculations above, there is a negligible difference between the two that can be attributed to operator or tool error. 


**Discussion Question 4:** Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values?
The measured and calculated values are listed in Table 7. The calculated values are in agreement with the measured values except the Thevenin Voltage. This is due to user error when measuring in lab. We were running out of time in the lab and did not acheive the correct reading. Other measurement errors could come from component tolerances of the resistors and simplifications of previous calculations. 

## Conclusion
This lab proved the validity of Kirchhoff's Voltage Law, Kirchhoff's Current Law, and Ohm's Law. Through multiple rounds of testing and calculations, the measured voltages and currents aligned with the calculated values derived from the laws. This lab taught us how to correctly measure current and voltage in a circuit while reinstating the knowledge of building parallel and series circuits from a previous course. We did run into issues in this lab, we did not measure the Thevenin Voltage correctly as you can see in Table 7 when comparing the measured and calculated values. We initially measured some voltages in AC and the values were not correct. We fixed this mistake because we used a DCPS and needed to measure the direct current and voltages through the system. This lab was good practice for measuring current and voltage in circuits. 