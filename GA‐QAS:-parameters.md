The object `EEnvironment` has other parameters such as `selection_func`, `crossover_func`, `mutate_func`, `threshold_func` which can be imported from below sub-module:

```py
from qoop.evolution import crossover, mutate, selection, threshold
```

or defined by yourself.

|   Parrameter   |             Default             |                                                        Function type                                                         |
| :------------: | :-----------------------------: | :--------------------------------------------------------------------------------------------------------------------------: |
| selection_func |   selection.elitist_selection   |                 $f$: [qiskit.QuantumCircuit] $\times$ $\mathbb{R}^{N}$ $\rightarrow$ [qiskit.QuantumCircuit]                 |
| crossover_func |  crossover.onepoint_crossover   | $f$: qiskit.QuantumCircuit $\times$ qiskit.QuantumCircuit $\rightarrow$ qiskit.QuantumCircuit $\times$ qiskit.QuantumCircuit |
|  mutate_func   |     mutate.layerflip_mutate     |                                $f$: qiskit.QuantumCircuit $\rightarrow$ qiskit.QuantumCircuit                                |
| threshold_func | threshold.compilation_threshold |                                             $f$: $\mathbb{R} \rightarrow$ {0,1}                                              |

_**Table**: Parameter functions for GA-QAS._
