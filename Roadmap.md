If you want to learn more about the Qiskit version strategy, check [qisk.it/semver](https://qisk.it/semver)

<details>
  <summary>Disclaimer</summary>
This roadmap is intended to provide guidance and does not constitute a contractual commitment. Items that do not make it into a specific version will be shifted to subsequent releases. Priorities may be adjusted or items deprioritized as needed. To ensure compatibility with upcoming changes, we recommend running your tests against the main branch, which remains functional and up-to-date. Additionally, most minor releases are preceded by a release candidate, available two weeks before, which can also be used for testing purposes.
</details>

<details>
  <summary>upcoming later releases...</summary>

# Qiskit 3.0

> [!TIP]
> **Qiskit 3.0** is not planned yet

 - ...

# Qiskit 2.8

> 📋 [Qiskit 2.8 backlog board](https://github.com/orgs/Qiskit/projects/72)   
> 🏁 [2.8.0 milestone (with planned release dates)](https://github.com/Qiskit/qiskit/milestone/101)

 * **C API** - work that extends or enhances the C API and its use <sup>[`C API` full board](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=C+API)</sup>

 * **Fault tolerance** - Work that gets us closer to compiling to a fault-tolerant ISA <sup>[`FT` full board](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=Fault+tolerance)</sup>
 
 * **Python independence** - Work that removes Python from core Qiskit infrastructure <sup>[`Python independence` full board](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=Python+independence)</sup>
 
 * **Performance improvements** - Work to improve the runtime and output quality of existing Qiskit functionality <sup>[`Performance` full board](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=Performance)</sup>
 
 * **Backend V3** - Add a new version of the backend abstract interface that is Rust native and exposed to Python and C <sup>[`BackendV3` full board](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=BackendV3)</sup>

 * **Other** ([Usability](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=Usability), [Documentation](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=Documentation), [unclassified](https://github.com/orgs/Qiskit/projects/72/views/1?sliceBy%5Bvalue%5D=_noValue))

</details>

# Qiskit 2.7

> [!TIP]  
> **Qiskit 2.7 is not released yet** and it is under development.

> 📋 [Qiskit 2.7 backlog board](https://github.com/orgs/Qiskit/projects/70)   
> 🏁 [2.7.0 milestone (with planned release dates)](https://github.com/Qiskit/qiskit/milestone/95)

 * **C API** - work that extends or enhances the C API and its use <sup>[`C API` full board](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=C+API)</sup>

   * Declare the C API a stable interface with ABI and API stability definitions
   * Transpiler from C:
     - [Expose Qiskit's transpiler pass library to C](https://github.com/Qiskit/qiskit/issues/17251)
     - [Enable `QkPassContext` access](https://github.com/Qiskit/qiskit/issues/17250), so passes written in C can share information
   * Classical expressions and variables:
     - [Extend the C API to support creation of classical expressions](https://github.com/Qiskit/qiskit/issues/16667) ([#16180](https://github.com/Qiskit/qiskit/pull/16180))
     - [Support for non-standalone variables](https://github.com/Qiskit/qiskit/issues/17101) ([#17141](https://github.com/Qiskit/qiskit/pull/17141))
   * Circuit introspection and construction:
     - [Retrieve and query custom operations from the C API](https://github.com/Qiskit/qiskit/issues/16622) ([#16808](https://github.com/Qiskit/qiskit/pull/16808))
     - [`qk_circuit_box` to build `box` control-flow instructions](https://github.com/Qiskit/qiskit/pull/16743)
     - [PBC access functions for `QkDag`](https://github.com/Qiskit/qiskit/issues/17298)
     - [Expose the OpenQASM 2 importer to the C API](https://github.com/Qiskit/qiskit/pull/16926)
   * `Target` coverage: [`Delay` support](https://github.com/Qiskit/qiskit/issues/14536) and [angle bounds plus the angle-wrapping pass](https://github.com/Qiskit/qiskit/issues/15307)
   * [Remove the `libpython` dependency on the standalone `libqiskit` build](https://github.com/Qiskit/qiskit/issues/14240)

 * **Fault tolerance** - Work that gets us closer to compiling to a fault-tolerant ISA <sup>[`FT` full board](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=Fault+tolerance)</sup>
   * Add MIR, the middle-end intermediate representation for fault-tolerant compilation ([RFC](https://github.com/Qiskit/RFCs/pull/82))
     - [Base structures for MIR](https://github.com/Qiskit/qiskit/pull/17074) and the [`LineGraph` data structure](https://github.com/Qiskit/qiskit/pull/17153)
     - [`Qid`](https://github.com/Qiskit/qiskit/pull/17209) and the [`ResourceTable` context object](https://github.com/Qiskit/qiskit/pull/17210)
     - [`Symbol`/`SymbolTable`](https://github.com/Qiskit/qiskit/pull/17219) and [`MirInstruction`/`MirOp`](https://github.com/Qiskit/qiskit/pull/17304)
   * Multi-IR pass manager across Rust/C/Python ([RFC](https://github.com/Qiskit/RFCs/pull/81))
     - [IR handoff between C and Python](https://github.com/Qiskit/qiskit/issues/17247) and a [shared pass manager instance](https://github.com/Qiskit/qiskit/issues/17248)
     - [Access to common Rust/C/Python types in `PassContext`](https://github.com/Qiskit/qiskit/issues/17249)
     - [Callbacks for the new pass manager](https://github.com/Qiskit/qiskit/issues/17246)
   * Pauli-based computation and Clifford+T pipelines:
     - [Extend `LitinskiTransformation` to 2-qubit rotation gates](https://github.com/Qiskit/qiskit/issues/16353) and [to combine PPRs](https://github.com/Qiskit/qiskit/pull/17194)
     - [Remove redundant PBC rotations before measure](https://github.com/Qiskit/qiskit/issues/15868)
     - [Pluggable RZ synthesis for the Clifford+T pipeline](https://github.com/Qiskit/qiskit/issues/15866)
     - [Zhang's algorithm for optimizing Pauli rotations](https://github.com/Qiskit/qiskit/issues/15086)

 * **Python independence** - Work to separate out Python in Qiskit's Rust data model and support compiling without libpython <sup>[`Python independence` full board](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=Python+independence)</sup>
   * Rust-native error types instead of `PyResult`: [for all Rust-native structs](https://github.com/Qiskit/qiskit/issues/15026) and [in the `qiskit-transpiler` crate](https://github.com/Qiskit/qiskit/issues/16117)
   * [Remove the `PyO3` dependency on the `qiskit-circuit` crate](https://github.com/Qiskit/qiskit/issues/16716) ([#16804](https://github.com/Qiskit/qiskit/pull/16804))
   * Complete the Rust pass manager task model: [`Task::Loop`](https://github.com/Qiskit/qiskit/issues/17078), [`Task::Switch`](https://github.com/Qiskit/qiskit/issues/17090) and [type correctness enforced at construction](https://github.com/Qiskit/qiskit/issues/17102)
   * [Add `Param::Expr` and use it in the Rust `Store` and `Delay`](https://github.com/Qiskit/qiskit/issues/17001)
   * [Rust-native annotations](https://github.com/Qiskit/qiskit/issues/16661)
   * [Control-flow support in the Rust circuit drawer](https://github.com/Qiskit/qiskit/pull/16063)

 * **Performance improvements** - Work to improve the runtime and output quality of existing Qiskit functionality <sup>[`Performance` full board](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=Performance)</sup>
   * [Port `PauliEvolutionGate` to Rust](https://github.com/Qiskit/qiskit/issues/15450), starting with its [Rust data model](https://github.com/Qiskit/qiskit/pull/16719)
   * [Introduce QPY 19, a format that more closely mirrors the Rust data model](https://github.com/Qiskit/qiskit/issues/16814) ([#16943](https://github.com/Qiskit/qiskit/pull/16943), [#17264](https://github.com/Qiskit/qiskit/pull/17264)), for smaller payloads, plus [parallel circuit loading](https://github.com/Qiskit/qiskit/pull/16989)
   * [Port the `Isometry` decomposition to Rust](https://github.com/Qiskit/qiskit/issues/17081), bottom-up through [`UCGate`/`DiagonalGate`](https://github.com/Qiskit/qiskit/pull/16908), [`MCGupDiag`](https://github.com/Qiskit/qiskit/pull/17086) and [the orchestration itself](https://github.com/Qiskit/qiskit/pull/17151); this also speeds up `StatePreparation` and unitary synthesis
   * [Port `QFTGate` to Rust](https://github.com/Qiskit/qiskit/pull/16991)
   * Transpiler tuning: [make Sabre generic over the analysis type](https://github.com/Qiskit/qiskit/pull/15799), [`skip_heuristic_layouts` in `SabreLayout`](https://github.com/Qiskit/qiskit/pull/16481) and a [configurable `TwoQubitPeepholeOptimization` heuristic](https://github.com/Qiskit/qiskit/pull/16290)

 * **Backend V3** - Add a new version of the backend abstract interface that is Rust native and exposed to Python and C <sup>[`BackendV3` full board](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=BackendV3)</sup>
   * [Implement the BackendV3 abstraction](https://github.com/Qiskit/qiskit/issues/16111) in Rust, with Python and C bindings
   * `QuantumProgram` maturity:
     - [tracing](https://github.com/Qiskit/qiskit/issues/16110) and [graph manipulation routines](https://github.com/Qiskit/qiskit/issues/16109)
     - [serialization](https://github.com/Qiskit/qiskit/issues/17047), so a program (or parts of it) can run in a remote environment
     - [slicing and concatenation `ProgramOp`s](https://github.com/Qiskit/qiskit/issues/17173) and a [bit-packed tensor data model](https://github.com/Qiskit/qiskit/issues/17241)
   * [`QuantumProgram` randomization](https://github.com/Qiskit/qiskit/issues/17169), a Qiskit-native successor to [Samplomatic](https://github.com/Qiskit/samplomatic)
   * Migration path: [a `BackendV2`-to-`BackendV3` converter class](https://github.com/Qiskit/qiskit/issues/16141) and a [migration guide](https://github.com/Qiskit/qiskit/issues/16143)

 * **Other** ([Usability](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=Usability), [Documentation](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=Documentation), [unclassified](https://github.com/orgs/Qiskit/projects/70/views/1?sliceBy%5Bvalue%5D=_noValue))
   * QPY: [connect Rust deserialization to Rust custom operations](https://github.com/Qiskit/qiskit/issues/17275), [support gates with non-standard fields in QPY 19](https://github.com/Qiskit/qiskit/issues/17040) and [track `Delay` durations as unsigned integers](https://github.com/Qiskit/qiskit/issues/16972)
   * Dynamic circuits: [new classical `expr.Range` specification](https://github.com/Qiskit/qiskit/pull/14618)
   * Transpiler usability: [add `CommutativeOptimization` to the pipeline](https://github.com/Qiskit/qiskit/pull/15464) and [let `HighLevelSynthesis` add ancilla qubits to the output circuit](https://github.com/Qiskit/qiskit/issues/17023)
   * [Bump the minimum supported Rust version to 1.91](https://github.com/Qiskit/qiskit/pull/17202)



# Qiskit 2.6

> [!IMPORTANT]  
> **Qiskit 2.6 is the current stable release**. Bug fixes are delivered through patch releases or in the next minor release, which typically follows about 3 months after 2.6.0 (released on Oct 16, 2026).

> 📝 [2.6 Release Notes](https://docs.quantum.ibm.com/api/qiskit/release-notes/2.6)  
> 🚀 [2.6 Release Summary](https://www.ibm.com/quantum/blog/qiskit-2-6-release-summary)  

 * **C API** - work that extends or enhances the C API and its use <sup>[`C API` full board](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=C+API)</sup>
    * Pass manager and Staged Pass Manager
    * [Expose low-level creation](https://github.com/Qiskit/qiskit/issues/15981)
    * backend representation

 * **Fault tolerance** - Work that gets us closer to compiling to a fault-tolerant ISA <sup>[`FT` full board](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=Fault+tolerance)</sup>
    * infrastructure for multi-IR
      - (hopefully) implement PBC IR
 
 * **Python independence** - Work that removes Python from core Qiskit infrastructure <sup>[`Python independence` full board](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=Python+independence)</sup>
    * Remove Python linker dependency: [remove `libpython` from `libqiskit`](https://github.com/Qiskit/qiskit/issues/14240)
 
 * **Performance improvements** - Work to improve the runtime and output quality of existing Qiskit functionality <sup>[`Performance` full board](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=Performance)</sup>
 
 * **Backend V3** - Add a new version of the backend abstract interface that is Rust native and exposed to Python and C <sup>[`BackendV3` full board](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=BackendV3)</sup>
    * Towards integrate Samplomatic library (for Python and C interfaces)
    * Datamodel for Quantum program

 * **Other** ([Usability](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=Usability), [Documentation](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=Documentation), [unclassified](https://github.com/orgs/Qiskit/projects/69/views/1?sliceBy%5Bvalue%5D=_noValue))
    * Dynamic circuits:
        - [Range support](https://github.com/Qiskit/qiskit/pull/14618)


<details>
  <summary>Show unmaintained releases</summary>

---

**These Qiskit versions are unmaintained**. This means that if a bug or issue is found in these versions, they **will not be updated**, and the **recommended action is to upgrade** to a maintained version.  

---

# Qiskit 2.5

> Qiskit 2.5 (released on Jul 2, 2026) was **superseded by Qiskit 2.6** (released on Oct 16, 2026), which is fully backward compatible. Upgrading to the latest Qiskit 2.x version is highly recommended.

> [!IMPORTANT]  
> **Qiskit 2.5 is the current stable release**. Bug fixes are delivered through patch releases or in the next minor release, which typically follows about 3 months after 2.5.0 (released on Jul 2, 2026).

> 📝 [2.5 Release Notes](https://docs.quantum.ibm.com/api/qiskit/release-notes/2.5)  
> 🚀 [2.5 Release Summary](https://www.ibm.com/quantum/blog/qiskit-2-5-release-summary)  

 * [Towards BackendV3 abstraction interface definition for executor](https://github.com/Qiskit/qiskit/issues/15902)
 * Preset pass-managers for Clifford+T and PBC
 * [Deepen Python independence of core Qiskit infrastructure](https://github.com/orgs/Qiskit/projects/64/views/1?sliceBy%5Bvalue%5D=Python+independence)
 * Expanded C API and increased access via Python and Rust
 * Transpiler performance improvements
 * Initial multi-IR staged pass-manager support
 * New default two-qubit transpiler optimizations


# Qiskit 2.4

> Qiskit 2.4 (released on Apr 8, 2026) was **superseded by Qiskit 2.5** (released on Jul 2, 2026), which is fully backward compatible. Upgrading to the latest Qiskit 2.x version is highly recommended.

> 📝 [2.4 Release Notes](https://docs.quantum.ibm.com/api/qiskit/release-notes/2.4)  
> 🚀 [2.4 Release Summary](https://www.ibm.com/quantum/blog/qiskit-2-4-release-summary)  

 - **Building C FFI**: Move Qiskit closer to safe transpiler passes with custom gates as a `pip install`-able C extension module
   * [support safe Python extension modules](https://github.com/Qiskit/qiskit/issues/15572)
   * [support for parameterized circuit](https://github.com/Qiskit/qiskit/issues/14990)
   * [extend the interface to call passes with `DAGCircuit` as a parameter](https://github.com/Qiskit/qiskit/pull/15614)
   * QPY serialization
      * [port to Rust](https://github.com/Qiskit/qiskit/pull/14166)
      * [support for loading older QPY versions](https://github.com/Qiskit/qiskit/pull/15663)
 - **Transpiler improvements**: New transpiler features and performance improvements in runtime and algorithms.  
 - **Dynamic circuits**:
   * [Annotations for individual `PackedInstructions` to prepare for Rust-native annotations later](https://github.com/Qiskit/qiskit/pull/15277)
   * Custom `call` instruction based on the [new ControlFlow structure](https://github.com/Qiskit/qiskit/pull/14568)
 - **Work toward fault tolerance**: Improve optimization of fault-tolerant circuits <!-- demo: show improvement on performance / memory benchmarks of compilation of PPM and PauliEvo gate -->
   * [what is needed for a preset passmanager that support FT circuits?](https://github.com/Qiskit/qiskit/issues/15457)
     - [Improved clifford-T pipeline](https://github.com/Qiskit/qiskit/pull/15625)
     - [new `SynthesizeRZRotations` pass](https://github.com/Qiskit/qiskit/pull/15641])
   * [Add `PauliProductRotationGate` to eventually replace `PauliEvolutionGate`](https://github.com/Qiskit/qiskit/pull/15720)


# Qiskit 2.3

> Qiskit 2.3 (released on Jan 8, 2026) was superseded by Qiskit 2.4 (released on Apr 8, 2026), which is fully backward compatible. Upgrading to the latest Qiskit 2.x version is highly recommended.

 - **Building C FFI**: Make it possible to write passes in C. For that: <!-- demo -->
   * `DAGCircuit` C FFI: To build custom transpiler passes in C
 - **Oxidizing**: moving components to Rust usually give performance improvements or/and allows to expose a C FFI on those components  
   * [Control flow](https://github.com/Qiskit/qiskit/pull/14568)
   * [Unitary synthesis QSD](https://github.com/Qiskit/qiskit/pull/14797)
 - **Work towards fault-tolerance**: Improve optimization of fault-tolerant circuits <!-- demo -->
   * New plugin for better Clifford+T synthesis: [gridsynth](https://github.com/Qiskit/qiskit/pull/15270)
   * [Adding `PauliProductMeasurement` instruction to support Pauli measurements](https://github.com/Qiskit/qiskit/pull/15126)
   * [Optimize the `OptimizeCliffordT` transpiler pass](https://github.com/Qiskit/qiskit/pull/14996)
   * [Speedup `LitinskiTransformation` pass](https://github.com/Qiskit/qiskit/pull/15318) 
 - **Transpiler performance**:
   * [Faster VF2](https://github.com/Qiskit/qiskit/issues/14866) (which probably also means better output)
   * [Unitary synthesis CX count improvement](https://github.com/Qiskit/qiskit/pull/14721)

# Qiskit 1.4

> [!IMPORTANT]
> Qiskit 1.4 was the last minor release of `1.*`. It had extended bug-fix support until Oct 13, 2025 (with the release of [1.4.5](https://pypi.org/project/qiskit/1.4.5/) and security support until Jun 2026 (with the release of [1.4.6](https://pypi.org/project/qiskit/1.4.6/)).

# Qiskit 2.2

> Qiskit 2.2 (released on Sep 19, 2025) was superseded by Qiskit 2.3 (released on Jan 8, 2026), which is fully backward compatible. Upgrading to the latest Qiskit 2.x version is highly recommended.

 - Expand C FFI: [Transpiler function and passes](https://github.com/Qiskit/qiskit/issues/14245)
 - Keep oxidizing:
   * [Transpiler passes for preset passmanagers](https://github.com/Qiskit/qiskit/issues/12208)
   * [Parameter classes](https://github.com/Qiskit/qiskit/pull/14757)
   * [QPY serialization](https://github.com/Qiskit/qiskit/issues/13131)
 - Working towards building a fault-tolerant transpiler:
   * [Litinski transform](https://github.com/Qiskit/qiskit/issues/14657)
 - [Expand target model for more constraints on instruction parameters](https://github.com/Qiskit/qiskit/issues/13784)


# Qiskit 2.1

> Qiskit 2.1 (released on Jun 19, 2025) was superseded by Qiskit 2.2 (released on Sep 18, 2025), which is fully backward compatible. Upgrading to the latest Qiskit 2.x version is highly recommended.

 - Expand C FFI to include:
   * [Circuit construction with standard gates](https://github.com/Qiskit/qiskit/issues/13276) 
   * [Target construction and interaction](https://github.com/Qiskit/qiskit/issues/14241)
 -  [Rust parameter expressions](https://github.com/Qiskit/qiskit/pull/13278)
 -  [Support annotations in boxes](https://github.com/Qiskit/qiskit/issues/13773)
 -  [Easier compilation to discrete basis sets](../issues/13695)
 -  [OpenQASM 3 exporters in Rust](https://github.com/Qiskit/qiskit/issues/13145)
 -  [Context aware DD](https://github.com/Qiskit/qiskit/pull/12825)
 -  [Clifford+T transpilation](https://github.com/Qiskit/qiskit/issues/13695)
 -  [Pending deprecations from circuit library should move to deprecations](https://github.com/Qiskit/qiskit/pull/13604)
 -  [Initial work for improving ObservablesArray ergonomics](https://github.com/Qiskit/qiskit/issues/14129)


# Qiskit 2.0

> Qiskit 2.0 (released on Mar 31, 2025) was superseded by Qiskit 2.1 (released on Jun 19, 2025), which is fully backward-compatible. Moving to the latest Qiskit 2.* version is highly encouraged.   

 - Initial support to build Qiskit C FFI as a standalone dynamic library
   - [Sparse Observable C API](https://github.com/Qiskit/qiskit/pull/13694)
 - Add structures to support deferred timing of dynamic circuits
   - [Add QASM3 stretch operation](https://github.com/Qiskit/qiskit/issues/13279)
   - [Initial support for `stretch` operations](https://github.com/Qiskit/qiskit/pull/13832) 
 - [Initial support for boxes in circuits](https://github.com/Qiskit/qiskit/pull/13869)
 - [Improvements in synthesis with fractional gates](https://github.com/Qiskit/qiskit/pull/13568)
 - [Removal of deprecated code in 1.*](https://github.com/Qiskit/qiskit/issues/13699)


# Qiskit 1.3

> Qiskit 1.3 (released on Nov 28, 2024) was superseded by Qiskit 1.4 (released on Feb 21, 2025), which is fully backward-compatible. Moving to the latest Qiskit 1.* version is highly encouraged.   

 - Most transpiler passes in Rust
 - Oxidized synthesis library
 - Circuit library generators in Rust

# Qiskit 1.2  

> Qiskit 1.2 (released on Aug 15, 2024) was superseded by Qiskit 1.3 (released on Nov 28, 2024), which is fully backward-compatible. Moving to the latest Qiskit 1.* version is highly encouraged.  

 - Rust representation of Quantum Circuits
 - 10x faster circuit construction with standard gates
 - Oxidized synthesis functions
 - Improvements to transpiler quality for optimization and layout

# Qiskit 0.46

> Qiskit [0.46.3](https://github.com/Qiskit/qiskit/milestone/62) is the last 0.* and reached end-of-life on Sep 27, 2024. Qiskit 0.* is now not supported and moving to a higher version is highly encouraged. In the same direction, `qiskit-terra` has no updates since then.

</details>