GA-QAS will consume much time in case of a high number of qubits/generation/circuit because it needs to run fitness function $(n_{circuit}\times n_{generation}$; therefore, GA-QAS automatically saves results at each generation. If we interrupt the process in the middle, we can load this folder and continue to run GA-QAS.

```
env = EEnvironment.load("folder name")
env.evol()
```

In case you want to run in more generations, you must set a new number of generations, then call `evol()` method:

```
env.set_num_generation(100)
env.evol()
```