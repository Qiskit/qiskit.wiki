<details>
  <summary>Disclaimer</summary>
This roadmap is intended to provide guidance and does not constitute a contractual commitment. Items that do not make it into a specific version will be shifted to subsequent releases. Priorities may be adjusted or items deprioritized as needed. To ensure compatibility with upcoming changes, we recommend running your tests against the main branch, which remains functional and up-to-date. Additionally, most minor releases are preceded by a release candidate, available two weeks before, which can also be used for testing purposes.
</details>

<details>
  <summary>Long-term Releases</summary>

# Qiskit 2.4
<!--
> [!IMPORTANT]
> Qiskit 2.4 is the last minor release of 2.* and it has extended support
-->

> 🏁 [2.4.0 milestone](https://github.com/Qiskit/qiskit/milestone/84)
<!--
- No new features
- Probably some minimal last-minute deprecations
-->
</details>

# Qiskit 3.0

> 🏁 [3.0.0 milestone](https://github.com/Qiskit/qiskit/milestone/76)

 - Compilation of circuits + observables
 - Add C FFI for:
   - building custom gates
   - building custom passmanagers
 - Work towards fault tolerant architectures and error correction 

# Qiskit 2.3

> [!TIP]  
> This release is not yet final and it is under development. However, you can install it from source by running `pip install .` in the directory containing the code from the `main` branch.

> 🏁 [2.3.0 milestone](https://github.com/Qiskit/qiskit/milestone/83)

 - Add C FFI for building custom transpiler passes. This needs:
   * `❗▶️` `DAGCircuit` C FFI
 - Keep oxidizing:
   * `❗▶️` [Continue moving transpiler passes](https://github.com/Qiskit/qiskit/issues/12208)
   * `❗▶️` [Control flow](https://github.com/Qiskit/qiskit/pull/14568)
   * `❗▶️` [QPY](https://github.com/Qiskit/qiskit/issues/13131) or/and OpenQASM3 serialization
 - Support for synthesis floor planning of abstract blocks
 - `🛑` [Dynamical Decoupling with stretch](https://github.com/Qiskit/qiskit/issues/14685)
 - `❗Transpiler performance: layout and routing improvements

<details>
  <summary>Legend</summary>

| Priority  | | Status |
| ------------| --- | ------------- |
| `‼️` Blocker for this release <br/> `❗` Important, but not a blocker <br/> `❣️` A nice-to-have <br/> `💔` Deprioritized | | `⏸️` Not yet started <br/> `▶️` On track. On the right path to make it into the release <br/>  `⚠️` At risk. There’s a chance this might need to be bumped to the next release <br/> `⤴️` Deferred to the next release. Very low chances to get in this release <br/>`🛑` On hold or blocked <br/>`✅` Done or practically done |  
</details>



# Qiskit 2.2

> [!TIP]  
> This release is not yet final and it is under development. However, you can install it from source by running `pip install .` in the directory containing the code from the `stable/2.2` branch, or install a pre-release (if available) with `pip install --pre qiskit`.

> 🏁 [2.2.0 milestone](https://github.com/Qiskit/qiskit/milestone/77)

 - Expand C FFI: [Transpiler function and passes](https://github.com/Qiskit/qiskit/issues/14245)
 - Keep oxidizing:
   * [Transpiler passes for preset passmanagers](https://github.com/Qiskit/qiskit/issues/12208)
   * [Parameter classes](https://github.com/Qiskit/qiskit/pull/14757)
   * [QPY serialization](https://github.com/Qiskit/qiskit/issues/13131)
 - Working towards building a fault-tolerant transpiler:
   * [Litinski transform](https://github.com/Qiskit/qiskit/issues/14657)
 - [Expand target model for more constraints on instruction parameters](https://github.com/Qiskit/qiskit/issues/13784)

# Qiskit 2.1

> ✨ [Technical release summary](https://www.ibm.com/quantum/blog/qiskit-2-1-release-summary)  
> 📝 [Release Notes](https://docs.quantum.ibm.com/api/qiskit/release-notes/2.1)  
> 🏁 [2.1.2 milestone](https://github.com/Qiskit/qiskit/milestone/85)    
> ~🏁 [2.1.1 milestone](https://github.com/Qiskit/qiskit/milestone/82)~  
> ~🏁 [2.1.0 milestone](https://github.com/Qiskit/qiskit/milestone/71)~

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

# Qiskit 1.4

> 📝 [Release Notes](https://docs.quantum.ibm.com/api/qiskit/release-notes/1.4)  
> 🏁 [1.4.5 milestone](https://github.com/Qiskit/qiskit/milestone/86) - unreleased    
> ~🏁 [1.4.4 milestone](https://github.com/Qiskit/qiskit/milestone/79)~  
> ~🏁 [1.4.3 milestone](https://github.com/Qiskit/qiskit/milestone/75)~  
> ~🏁 [1.4.1 milestone](https://github.com/Qiskit/qiskit/milestone/74)~  
> ~🏁 [1.4.0 milestone](https://github.com/Qiskit/qiskit/milestone/52)~  


> [!IMPORTANT]
> Qiskit 1.4 is the last minor release of 1.*. As such, it has extended support and will stop having bug-fix support not earlier than 6-months after the release of Qiskit 2.0 (around Sep 2025). 1.4 is the transitional release. Therefore, if no deprecation warnings are raised in 1.4, you are probably ready to move to 2.0.

 - No significant new features
 - Minimal deprecation warnings for 2.0 removals and API changes
 - [`QuantumCircuit.estimate_duration()` to compute the estimated duration of a scheduled circuit and replace the deprecated `QuantumCircuit.duration` attribute](https://github.com/Qiskit/qiskit/pull/13783/).
 - [The `PendingDeprecationWarning`s in the circuit library are promoted to `DeprecationWarning`s](https://github.com/Qiskit/qiskit/issues/13589)

<details>
  <summary>Show unmaintained releases</summary>

---

**These Qiskit versions are unmaintained**. This means that if a bug or issue is found in these versions, they **will not be updated**, and the **recommended action is to upgrade** to a maintained version.  

---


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