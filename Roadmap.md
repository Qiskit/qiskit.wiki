# The QISKit Roadmap 2017

With a very successful r0.2 release behind us, now is the good time to look towards the future. We are going to try to look out 6-12 months, establish a set of goals we want to work towards. When planning, we typically look at potential work from three perspectives:

* **Streamlining the building of quantum programs:** As the quantum programs get more advanced we need new features to make the work flow simpler. Features include load/save, better inquires about backend information (configuration/calibrations/parameters/status/time laps), and libraries to load different tools for quantum programs (tomography/randomized benchmarking/optimization) and optimization of quantum and classical cost functions. 
* **Improved compiling and running of quantum programs:** At the heart of QISKit is the ability to launch a job on different backends these include simulators and real devices. Feathers to be added are improved simulators, additional simulators (c++, Clifford, t-gate simulators), smarter compilers (the current one just unrolls and then swaps to the configuration and then compresses single qubit gates), and methods such as a quantum initiator (you give a quantum state and it returns the circuit to make it).  
* **Methods for combining data from quantum programs and visualizations:** As the quantum programs become more advance we don't just want to look at the counts for each circuit. These will be combined together for all elements of the program to evaluate some function (cost function, observable, state reconstruction) and such we need tools to do this. These include verification methods such as tomography and randomized benchmarking, optimization of classical cost functions, optimization of quantum cost functions, and more. Even after evaluating the complicated function the visualization of this results is important. Some important simple additions are plotting ability to plot the Bloch sphere, q-sphere, pauli-vectors, spin Wigner functions, Pauli Transfer Matrix etc. 

QISKit will continue to update regularly, and we'll make progress against each of the following themes during each iteration. 

# Streamlining the building of quantum programs

* Load/Save a quantum program: The ability to save a quantum program with a file structure 
quantum_program.json - the data save in the quantum program without the executions 
circuit_name/configuration.json - 
circuit_name/date/ - 
save_date/circuit_name/parameters.json -  
execution/results - 
 

* Better inquires about backend information: There should be the ability to 

* Libraries to load different tools for quantum programs:

# Improved compiling and running of quantum programs

* Simulators:
* Compliers:
* Initiators:

# Methods for combining data from quantum programs and visualizations

* Data processing tools:
* Visualization tools:  

## Backend documentation and integration

## Better compiling tools

- Randomized compiling for reducing error
- CNOT + SU(2) template-based optimization
- CNOT + SU(2) peephole optimization
- Do we want to consider circuit synthesis over discrete gate sets?

## Improved simulation 

## Extra tools for optimizations 

## Extra tools for tomography

## Extra tools for randomized benchmarking

## Improved simulation

# Summary

These are examples of just some of the work we will be focusing on in the next 6 to 12 months. We will continuously adapt the plan based on feedback. Please follow along and let us know what you think!