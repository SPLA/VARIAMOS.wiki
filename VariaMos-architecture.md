VariaMos is an open-source Java-based tool developed using Java 1.7   
Given that it’s often much easier to digest and understand a project that has  been split into smaller, inter-dependent modules. Variamos’ architecture is decomposed into different modules instead of having a monolithic application. The following figure shows its high-level architecture. 

#### Variamos Modules and uses architectural view
![VariaMos Modules and uses view](https://github.com/lufe089/VARIAMOS/blob/RefVersion1.1.0.1/docs/diagrams/VariaMos%20modulesArchitecture.png)

#### Modules description
VariaMos has two main layers, the front-end with the Graphical User Interface (GUI), represented in yellow, and the back-end, represented in green, which is where all required functionalities are implemented. Inside the back-end layer there are two types of modules: supporting modules and functional modules.   
* **Supporting modules** (i.e., common and IO) provide basic operations used by different VariaMos' modules. To avoid circular dependencies, these modules should not depend on any functional or GUI modules. 
  * Common: provides exceptions handling and utilities shared for all the modules. For easy maintenance notice that this modules does not use any module for VariaMos, but is used for all the modules. 
  * I/O: provides functionalities related to VariaMos interoperability such as export XLS files, read and save JSON files, save/load models to/from XML files. We plan to extent this functionality for reading and saving variability models in different formats such as SPLOT or FAMA files.
* **Functional modules** (i.e., Dynamic modelling modules and analysis modules) implement main functionalities.
    * Analysis modules:
        * HLCL: implements a high-level constraint language, by means of Java objects, used to express models in an agnostic level.
        * Solver: implements operations for reasoning with each particular constraint language according with the solver at hand. Currently, VariaMos supports SWI Prolog as solver, but we plan incorporate other solvers in the near future.  This module also has rules to convert high-level constraints, expressed by using the HLCL module, into constraints expressed in SWI Prolog, but extensible for supporting other solver notations. 
        * Reasoning: supports semantic verifications such as to identifiy if a model is void and to identify dead and false optional elements, redundancies, false product line, and (in)valid configurations. Also, this module suggest corrections to fix those defects.
    * Dynamic modelling modules:
      * Dynsup: this module  provide extensibility hooks for defining new variability meta-models and also supports 
       simulation operations, and adaptations according to external contexts and modeling using different views.