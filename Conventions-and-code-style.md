# General naming rules

## Files naming:
```
  * : Not a OO style file, functional programming (or static functions only) Ex. Utility
 U* : Unique instance class only (Singleton pattern) Ex. UCoreEngine have only one instance in this project
 C* : Standard class (can be instantiated, destroyed, inherited...) Ex. CCamera is classic OO class
 H* : Header declarations only (short files with compile-time initialization) Ex. HInternalTypes references aliases
```

## Classes/Structures naming:
Mostly like files naming
```
 U* : Unique instance class only (Singleton pattern) Ex. UCoreEngine have only one instance in this project
 C* : Standard class (can be instantiated, destroyed, inherited...) Ex. CCamera is classic OO class
```

## Variables naming:
Think about IntelliSense...
```
a_* : Argument. Use it in the arguments variables of prototypes, (not in the prototypes of header declarations!)
m_* : Member class variable (as french "attributs"). Each this->var must beginning with m_!
```

## Aliases
The use of basic types is prohibited: size in memory of int/float and whatsoever is platform dependent, so instead better use non standard types like GLint from openGL (fixed-size and implicit casting) or from glm! 
Aliases are also used (defined in HInternalTypes.h), to prevent multiple modifications if type implementation will change among time.
For example MatPhetamine::

## Loops

# Examples
