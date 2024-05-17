In various quantum optimization problems, choosing the right ansatz is a critical point that will affect to the result, many template ansatz has been proposed, such as Graph ansatz, EffecientSU, … but it limited to the application which you can apply. Then, we propose a search engine, this search engine can take your problem as input and return for you a good ansatz.

Let’s start!

# Step 1. Define problem (W state preparation)

In this post, we will use a Python package named $\langle qo|op \rangle$, which is a core package for our various research, including this research. You can download it via:

`!git clone https://github.com/vutuanhai237/qoop.git`

Note that you should put it on the same level as your Python/Jupyter Notebook file. If not, you should include this line to config the path:

```
import sys
sys.path.insert(..)
```
The required packages are qiskit, matplotlib, and tdqm. First, we define the problem, take example quantum state preparation, more easier W state preparation. 3-qubit W state is defined as:

$$
|W_3\rangle=V|000\rangle=\frac{1}{\sqrt{3}}(|001\rangle+|010\rangle+|100\rangle)
$$

And so on for a larger number of qubits. If we want to prepare such a state, we will need to care about the unitary operator $V$, but in some cases, $V$ requires large resources (such as large depth and number of gates). Then, we want to find another unitary $U(\theta)$ that is "equal" to V, $U(\theta)$ requires fewer resources than $V$ but consumes an initial to optimize $\theta$. The problem comes from here: the structure of $U$, or ansatz $U$, affects how "hard" and "large" this optimization process is.

You can try to prepare W state by using $\langle qo|op \rangle$, a wiki can be found [here](https://github.com/vutuanhai237/qoop/wiki/Advance:-Custom-state-preparation):

```
from qoop.compilation.qsp import QuantumStatePreparation
from qoop.core import ansatz, state

compiler = QuantumStatePreparation(
    u = ansatz.g2(num_qubits = 3, num_layers = 1)
    target_state = state.w(num_qubits = 3).inverse()
) # Define optimization process
compiler.fit() # Begin to optimize
compiler.plot() # Plot optimization process
```

Insert a image here

Make sure that you can run the above code; then we wrap it into a function $f: U \rightarrow \mathbb{R}$, the return value of this function is the (1 - cost value) of the optimization process, that means near 1 is good.

```
import qiskit
def fitnessW(qc: qiskit.QuantumCircuit):
    compiler = QuantumStatePreparation(
        u = qc,
        target_state = state.w(num_qubits).inverse()
    ).
    compiler.fit()
    return 1 - compiler.metrics['loss_fubini_study'][-1]
```

# Step 2. Genetic algorithm

# insert image here
A genetic algorithm (GA) is a heuristic algorithm based on a genetic combination process. GA processes include Selection, Cross-over, and Mutation. We treat ansatz as an individual in the population (where gates are its genes).

|   Process  |                                                     Method                                                    |
|:----------:|:-------------------------------------------------------------------------------------------------------------:|
| Population generation | A $n$ ansatz is initialized from a pool gate (Clifford+Ri+CRi) with certain provided metadata|
|  Selection | Get fitness value from fitness function; simply sort from high to low, take 1/2                               |
| Cross-over | Divide 2 ansatz into four parts, then combine each two parts into 2 new ansatz                                |
| Mutation   | Each gate on ansatz has a small probability of mutating to another gate (with the same number of qubits) in the pool |

The overall process can be viewed in Fig.2.

In GA, some hyper-parameters need to be considered and defined before you run GA-QAS:

```
from qoop.evolution.environment import EEnvironmentMetadata
env_metadata = EEnvironmentMetadata(
        num_qubits, # As its name
        depth, # Ansatz depth you want
        num_circuit, # Number of ansatz per generation
        num_generation, # Number of generation/iteration for GA 
        prob_mutate # Mutation probability, usually as small as 0.01 (1%)
)
```















