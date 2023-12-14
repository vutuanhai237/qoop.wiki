```
import numpy as np
# Vector form
U = np.array(np.random.uniform(size=2**2))
# Matrix form
theta = np.pi/2
U = np.array([[1, 0, 0, 0], 
              [0, np.cos(theta), 0, np.sin(theta)], 
              [0, 0, 1, 0],
              [0, np.sin(theta), 0, -np.cos(theta)]]
)
compiler = QuantumStatePreparation.prepare(U)
```