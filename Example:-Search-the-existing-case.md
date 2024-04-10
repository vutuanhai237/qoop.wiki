An example of preparing a 3-qubit W state with the error (infidelity) is 0.001.
Here, we search for suitable ansatz and its parameters in the existing database. If the required state is hard, then we will notify "Can not find ...".

```
from qoop.qcompilation.qsp import QuantumStatePreparation
compiler = QuantumStatePreparation.prepare(
    state = 'w',
    num_qubits = 3,
    error_rate = 0.001)
```
Currently, we provide **state** 'ghz', 'w' and 'ame' and **num_qubits** from 3 to 5. The priority is to return the minimized depth; the lower the error rate, the higher the depth.