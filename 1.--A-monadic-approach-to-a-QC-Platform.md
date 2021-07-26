The questions is what does it mean to build a framework with  monadic semantic models  for quantum computing. 

Monads model side effects such as state, evolution, I/O … in a very efficient way. Prior research papers have used monads to explain (_elegantly_) superposition, entanglement and interference [1]. 

λ-calculus uses variable binding and substitution to apply a function to an argument and forming functions by abstraction.  λ-calculus is Turing complete and provides a extremely simple model of computation. Functional programming languages today implement several aspects of λ-calculus.

Monads and λ-calculus provide sufficient formalism to understand and represent a quantum state and its evolution.  

A qubit is represented as a column vector in 2D complex vector space (Hilbert space) with a norm equaling 1.

**_E = mc<sup>2</sup>_**

<img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">

<img src="https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" title="\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />

\alpha

The ratio of the momentum to the velocity is
the relativistic mass, m.

![f1]

And the relativistic mass and the relativistic
kinetic energy are related by the formula:

![f2]

Einstein wanted to omit the unnatural second term
on the right-hand side, whose only purpose is
to make the energy at rest zero, and to declare
that the particle has a total energy, which obeys:
![f3] which is a sum of the rest energy ![f4]
and the kinetic energy.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=E_k=mc^2-m_0c^2
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=E=mc^2
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=m_0c^2

## # Language features
- Anonymous functions along with closures

   In Java, lambda (aka anonymous function "no-name function") is a language constructs. Closure is an implementation technique, wherein it can access variables that are not its parameters. 

- 
   





References:

[1] Juliana K. Vizzotto has authored/co-authored several papers that discuss quantum computations using monads (functional languages such as Haskell).