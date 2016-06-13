## Files naming:
```
 * : Not a OO style file, functional programming (or static functions only) Ex. Utility
U* : Unique instance class only (Singleton pattern) Ex. UCoreEngine have only one instance in this project
C* : Standard class (can be instantiated, destroyed, inherited...) Ex. CCamera is classic OO class
H* : Header declarations only (short files with compile-time initialization) Ex. HInternalTypes references some aliases
```

## Variables naming:
Used for Intellisense
```
a_* : Argument. Use it in the arguments variables of prototypes, in the functions (not in the prototypes of header declarations!)
m_* : Member class variable (as french "attributs"). Each this->var must beginning with m_!
```