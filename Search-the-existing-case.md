Example of preparing a W state of 3 qubits with the error is 0.001.

```
import numpy as np
import qsee
compiler = QuantumStatePreparation.prepare(
    state = 'w',
    num_qubits = 3,
    error_rate = 0.001)
```