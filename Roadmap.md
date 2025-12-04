If you want to learn more about the Qiskit version strategy, check [qisk.it/semver](https://qisk.it/semver)

<details>
  <summary>Disclaimer</summary>
This roadmap is intended to provide guidance and does not constitute a contractual commitment. Items that do not make it into a specific version will be shifted to subsequent releases. Priorities may be adjusted or items deprioritized as needed. To ensure compatibility with upcoming changes, we recommend running your tests against the main branch, which remains functional and up-to-date. Additionally, most minor releases are preceded by a release candidate, available two weeks before, which can also be used for testing purposes.
</details>

<details>
  <summary>Long-term Releases</summary>

# Qiskit 3.0

> 🏁 [3.0.0 milestone](https://github.com/Qiskit/qiskit/milestone/76)

 - Compilation of circuits + observables
 - Building C FFI:
   - for custom passmanagers
 - Work towards fault tolerant architectures and error correction 

# Qiskit 2.N

> <!-- [!IMPORTANT] -->  
> Qiskit 2.N will be the final minor release in the 2.x series and, as such, will receive extended bug-fix support for at least 6 months after the release of Qiskit 3.0, and security fixes for 12 months.  

> <!--[!TIP]   -->
> The release date of Qiskit 2.N depends on when Qiskit 3.0 ships, which is not yet scheduled but is likely in 2026.  
> Until then, the 2.x series will continue with minor releases (and new backwards-compatibility features) on the usual ~3-month cadence.
> The last minor release in the 2.x series (2.N) will have no new features and will be released just before Qiskit 3.0.  

- No new features
- Probably some minimal last-minute deprecations

# Qiskit 2.5

> 🏁 2.5.0 milestone (TBD)

 * Deferred from previous releases
 * Rust/C pass manager
 * Circuit "floor planning” for fitting “larger” virtual circuits into smaller physical devices by reuse, etc
 * Some support for doing resource estimation <!-- (perhaps then tagging instructions with annotations to control high-level synthesis error budgets) -->
 * New OpenQASM 3 handling
 * [`BasisConstructor`](https://github.com/Qiskit/qiskit-basis-constructor?tab=readme-ov-file#expected-uses) as a more efficient alternative to `BasisTranslator`

</details>

# Qiskit 2.4

> 📋 [Qiskit 2.4 backlog board](https://github.com/orgs/Qiskit/projects/63)  
> 🏁 [2.4.0 milestone](https://github.com/Qiskit/qiskit/milestone/84)  


# Qiskit 2.4

📋 [Qiskit 2.4 backlog board](https://github.com/orgs/Qiskit/projects/63)  
🏁 [2.4.0 milestone](https://github.com/Qiskit/qiskit/milestone/84)

 - **Building C FFI**: Move Qiskit closer to safe transpiler passes with custom gates as a `pip install`-able C extension module
   * remove `libpython` from `libqiskit`
   * `P0`: be able to define custom gates in Rust or C
   * `P0`: support safe Python extension modules
   * `P1`: [Parameterized circuit](https://github.com/Qiskit/qiskit/issues/14990)
   * `P1`: extend the interface to call passes with `DAGCircuit`
 - **Transpiler improvements**: New transpiler features and performance improvements in runtime and algorithms.  
   * new `UnitarySynthesis` work to enable parallel 2Q optimization
   * Audit preset pass manager to to remove or adjust transpilation pipelines
 - **Dynamic circuits**:
   * Annotations for individual `PackedInstructions` to prepare for Rust-native annotations later
   * Custom `call` instruction based on the [new ControlFlow structure](https://github.com/Qiskit/qiskit/pull/14568)
 - **Work toward fault tolerance**: Improve optimization of fault-tolerant circuits <!-- demo: show improvement on performance / memory benchmarks of compilation of PPM and PauliEvo gate -->
   * what is needed for a preset passmanager that support FT circuits?
   * port `PauliEvolutionGate` to Rust


<details>
  <summary>Legend</summary>

| Priority  | | Status |
| ------------| --- | ------------- |
| `P0` Blocker for this release <br/> `P1` Important, but not a blocker <br/> `P2` A nice-to-have <br/> `DP` Deprioritized | | `⏸️` Not yet started <br/> `▶️` On track. On the right path to make it into the release <br/>  `⚠️` At risk. There’s a chance this might need to be bumped to the next release <br/> `⤴️` Deferred to the next release. Very low chances to get in this release <br/>`🛑` On hold or blocked <br/>`✅` Done or practically done |  
</details>

# Qiskit 2.3

> [!TIP]  
> This release is not yet final and it is under development. However, you can install it from source by running `pip install .` in the directory containing the code from the `main` branch.

> 📋 [Qiskit 2.3 backlog board](https://github.com/orgs/Qiskit/projects/59)  
> 🏁 [2.3.0 milestone](https://github.com/Qiskit/qiskit/milestone/83)

 - **Building C FFI**: Make it possible to write passes in C. For that: <!-- demo -->
   * `P0▶️` [`DAGCircuit` C FFI](https://github.com/Qiskit/qiskit/pull/15337/): To build custom transpiler passes in C
   * `P1⤴️` [Parameterized circuit](https://github.com/Qiskit/qiskit/issues/14990)
   * `P2⤴️` Extend the interface to call passes with `DAGCircuit`
 - **Oxidizing**: moving components to Rust usually give performance improvements or/and allows to expose a C FFI on those components  
   * `P0✅` [Control flow](https://github.com/Qiskit/qiskit/pull/14568)
   * `P1▶️` [QPY](https://github.com/Qiskit/qiskit/pull/14166) or/and OpenQASM3 serialization
   * `P1✅` [Unitary synthesis QSD](https://github.com/Qiskit/qiskit/pull/14797)
 - **Work towards fault-tolerance**: Improve optimization of fault-tolerant circuits <!-- demo -->
   * `P1▶️` New plugin for better Clifford+T synthesis: [gridsynth](https://github.com/Qiskit/qiskit/pull/15270)
   * `P1✅` [Adding `PauliProductMeasurement` instruction to support Pauli measurements](https://github.com/Qiskit/qiskit/pull/15126)
   * `P1✅` [Optimize the `OptimizeCliffordT` transpiler pass](https://github.com/Qiskit/qiskit/pull/14996)
   * `P1✅` [Speedup `LitinskiTransformation` pass](https://github.com/Qiskit/qiskit/pull/15318) 
 - **Transpiler performance**:
   * `P1` Layout and routing improvements
     - `P1✅` [Faster VF2](https://github.com/Qiskit/qiskit/issues/14866) (which probably also means better output)
   * `P1✅` [Unitary synthesis CX count improvement](https://github.com/Qiskit/qiskit/pull/14721)
   * `DP⏸️` [`BasisConstructor`](https://github.com/Qiskit/qiskit-basis-constructor?tab=readme-ov-file#expected-uses) as a more efficient alternative to `BasisTranslator`

<details>
  <summary>Legend</summary>

| Priority  | | Status |
| ------------| --- | ------------- |
| `P0` Blocker for this release <br/> `P1` Important, but not a blocker <br/> `P2` A nice-to-have <br/> `DP` Deprioritized | | `⏸️` Not yet started <br/> `▶️` On track. On the right path to make it into the release <br/>  `⚠️` At risk. There’s a chance this might need to be bumped to the next release <br/> `⤴️` Deferred to the next release. Very low chances to get in this release <br/>`🛑` On hold or blocked <br/>`✅` Done or practically done |  
</details>

# Qiskit 2.2

> [!TIP]  
> Qiskit 2.2 is the current stable release.
> Bug fixes are delivered through patch releases or in the next minor release, which typically follows about 3 months after 2.2.0.

> 🏁 [2.2.4 milestone](https://github.com/Qiskit/qiskit/milestone/90) unreleased    
> ~🏁 [2.2.3 milestone](https://github.com/Qiskit/qiskit/milestone/89?closed=1)~    
> ~🏁 [2.2.2 milestone](https://github.com/Qiskit/qiskit/milestone/88?closed=1)~  
> ~🏁 [2.2.1 milestone](https://github.com/Qiskit/qiskit/milestone/87?closed=1)~   
> ~🏁 [2.2.0 milestone](https://github.com/Qiskit/qiskit/milestone/77?closed=1)~

 - Expand C FFI: [Transpiler function and passes](https://github.com/Qiskit/qiskit/issues/14245)
 - Keep oxidizing:
   * [Transpiler passes for preset passmanagers](https://github.com/Qiskit/qiskit/issues/12208)
   * [Parameter classes](https://github.com/Qiskit/qiskit/pull/14757)
   * [QPY serialization](https://github.com/Qiskit/qiskit/issues/13131)
 - Working towards building a fault-tolerant transpiler:
   * [Litinski transform](https://github.com/Qiskit/qiskit/issues/14657)
 - [Expand target model for more constraints on instruction parameters](https://github.com/Qiskit/qiskit/issues/13784)

# Qiskit 1.4

> 📝 [Release Notes](https://docs.quantum.ibm.com/api/qiskit/release-notes/1.4)   
> 🏁 [1.4.6 milestone](https://github.com/Qiskit/qiskit/milestone/91) (only security bug fixes)  
> ~🏁 [1.4.5 milestone](https://github.com/Qiskit/qiskit/milestone/86?closed=1)~    
> ~🏁 [1.4.4 milestone](https://github.com/Qiskit/qiskit/milestone/79?closed=1)~  
> ~🏁 [1.4.3 milestone](https://github.com/Qiskit/qiskit/milestone/75?closed=1)~  
> ~🏁 [1.4.1 milestone](https://github.com/Qiskit/qiskit/milestone/74?closed=1)~  
> ~🏁 [1.4.0 milestone](https://github.com/Qiskit/qiskit/milestone/52?closed=1)~  


> [!IMPORTANT]
> Qiskit 1.4 is the last minor release of 1.*. As such, it had extended bug-fix support until Oct 13, 2025 (with the release of [1.4.5](https://pypi.org/project/qiskit/1.4.5/). 1.4 is the transitional release. Therefore, if no deprecation warnings are raised in 1.4, you are probably ready to move to 2.0.
> **The 1.4 series has security support until April 2026**.

<details>
  <summary>Show unmaintained releases</summary>

---

**These Qiskit versions are unmaintained**. This means that if a bug or issue is found in these versions, they **will not be updated**, and the **recommended action is to upgrade** to a maintained version.  

---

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