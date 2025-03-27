# Transistors

A transistor is an electrical component that when powered, allows current 
<img src="https://github.com/OverwriteMatrix/RosettaCode/blob/main/Wiki/Images/Transistor.png" align="Left" width=150 title="Transistor">                 
to flow through it. When the transistor is not powered it does not. \
Similar to a water spigot. Transistors allow us to create logical \
gates by turning power on and off by turning on the transistor(s) or not.

# Boolean Logic & Logic Gates - CCCS#3

Binary: Binary is a base-2 number system that uses only two digits: 0 and 1. It is the fundamental language of computers, where data is represented using sequences of binary digits (bits). Each binary digit corresponds to a power of 2, making it efficient for digital circuits and logical operations.\
"On" state or "true" is represented by electricity flowing (1)\
"Off" state or "false" is represented by no electricity flowing (0)\
#### Why Binary?
The more intermediate states between on and off (more numbers) the harder it is to keep them separate (low on power = even harder)\
Placing signals as far apart as possible gives us distinct signals that minimize issues\
Computers also use binary because Boolean Algebra already existed.
- Operations in Boolean Algebra: Not, And, Or

## Three Basic Logic Gates
<table>
<tr>
<th>Name:</th>
<th>Info:</th>
<th>Truth Table:</th>
</tr>

<tr>
<th>And</th>
<td>And takes in two boolean values. Both input A <i>and</i> input B need to be true for the output to be true otherwise it is false</td>
<td>And Truth Table</td>
</tr>

<th>Or</th>
<td>Or takes in two boolean values. Either input A <i>or</i> input B need to be true for the output to be true otherwise it is false</td>
<td>Or Truth Table</td>
</tr>

<tr>
<th>Not</th>
<td>Not Takes a single Boolean value and negates (inverts) it</td>
<td>
<table>
<tr>
<th>Input</th>
<th>Output</th>
</tr>
<tr>
<td>True</td>
<td>False</td>
</tr>
<tr>
<td>False</td>
<td>True</td>
</tr>
</table>
</td>
</tr>
</table>

#### Three Basic Logic Gates: Resistor Logic

![And Logic Gate](https://github.com/OverwriteMatrix/RosettaCode/blob/main/Wiki/Images/AndLogicGate.png)
![Or Logic Gate](https://github.com/OverwriteMatrix/RosettaCode/blob/main/Wiki/Images/OrLogicGate.png)
![Not Logic Gate](https://github.com/OverwriteMatrix/RosettaCode/blob/main/Wiki/Images/InverterNotLogicGate.png)

