```
from qsee.compilation.qsp import QuantumStatePreparation
from qsee.core import ansatz, state
import qiskit
#define a custom ansatz
def custom_ansatz(num_qubits: int) -> qiskit.QuantumCircuit:
    qc = qiskit.QuantumCircuit(num_qubits)
    thetas = qiskit.circuit.ParameterVector(
        'theta', 2 * num_qubits)
    j = 0
    for i in range(num_qubits):
        qc.rx(thetas[j], i)
        qc.rz(thetas[j + 1], i)
        j += 2
    return qc    
#run the compiler  
num_qubits = 2
compiler = QuantumStatePreparation(
    u = custom_ansatz(num_qubits)
    target_state = {'w',num_qubits}.inverse()
).fit(
    num_steps = 200, 
    optimizer = 'qng_fubini_study', 
    metrics_func = [
        'loss_basic', 
        'compilation_trace_fidelities'
    ]
)
#plot figure
compiler.plot()
```