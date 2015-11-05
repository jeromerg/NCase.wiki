
Guidelines
----------

- 100% dependency injection: No critical static implementations
- 100% DI-Container agnostic. The final wiring is performed by [autofac](http://autofac.org/), but the core implementation of NCase has no dependency to it.
- Dependency Checking: [NsDepCop][nsdepcop] checks multiple dependency rules to enforce layering of the framework.

Three levels of abstraction
---------------------------

- NCase: contains implementations like `AllCombinations`
- NDsl: contains implementations like `Def`, base class of `AllCombinations`. Alternative definitions could be implemented in completely different contexts.
- NVisitor: extendable visitor implementations, used to perform analysis and transformations of definition records.

In addition, re-usable utility classes are commited in a separated assembly called NUtil. It contains algorithms, linq extensions, and multiple utility classes.

Layers
------

- Front : Accent put on usability
    - Ui
        - End-users should see/use only this layer
        - Artefacts following 'Zapi' pattern
        - Extension methods used to add functionalities to artefacts
    - Api : required to add new functionalities. Contains interfaces that are not in Ui of artefact models and services
    - Imp : all implementations
- Back : Accent put on functionalities
    - Api
    - Imp
- All : contains Id classes

[nsdepcop]: https://nsdepcop.codeplex.com/