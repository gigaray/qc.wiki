### -- Notation --
* Reset or Reset to '0' |0>
* Hadamard H
* measurement ->  

|0> + X -> '1':100%

## Basics Hadamard

|0> + H -> '0':50%, '1':50%

is same as

|0> + H -> |0>:50%, |1>:50%

Output of Hadamard is really a 'continuum' of states - 
* black 
* white
* 50%/50% 

are just 3 out of several possibilities. Though when we measure it collapses to '0' or '1'.

### Collapsing a superposition
Case 1
|0> + H -> '0' -> '0':100% -> '0':100%

Case 2
|0> + H -> '1' -> '1':100% -> '1':100%

### Hadamard vs Measurement : which one delivers randomness?
The fact a qubit state is more than '0' or '1' is indicated by the following
|0> + H + H -> '0':100%

_observation_: **Passing through two successive Hadamard gates leaves the qubit unchanged**

|0> + X + H + H -> '1':100%

Randomness is not a property of the 'H' gate - it is rather the property of measurement
(And Measurement is destructive)

_Observation_: Hadamard gate is really a half-rotation around the axes between x axis and z axis

_Observation_: The previous observation also facilitates the understanding of two successive H gates leads to the state what the qubit started with.

## Illustrating Gates
###  bloch sphere -
* North pole is |0> and South pole is |1> 
* the equator is along 'X' and 'Y' plane

**X-Gate**</p>
With 'X' gate wherein the half-rotation along x-axis moves qubit in state |0> to |1> (or vice versa)

_Observation_: **Hence NOT gate is also 'X' gate **


**Y-Gate and Z-Gate**</p>
Similarly these gates are half-rotation along the respective axis


