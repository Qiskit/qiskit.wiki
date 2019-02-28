During Qiskit Camp, there were a small discussion about how the high level API should look for a better workflow.
```
def assemble(circuits, (optional) run_config):
   ...
   return obj

def transpile(circuit, passmanager)
   ...
   return circuit

def synthesize(circuits, compile_conf)
  optimized_circuits = []
  parallel_for circuit in circuits:
    passmanager = choose_pass_manager(compile_conf)
    circuit = transpile(circuit, passmanager)
    optimized_circuits.append(circuit)
  return optimized_circuits

def choose_pass_manager(compile_conf)
   ...
   return passmanager

def execute(circuits, backend):
   compile_conf = backend.configuration
   circuits = synthesize(circuits, compile_conf)
   qobj=assemble(circuits, compile_conf(?))
   backend.run(qobj)
```

Chris made a case for changing the `run_config` header in the Qobj without running `assemble` via, for example, an `update_qobj(qobj, run_config)` function. 