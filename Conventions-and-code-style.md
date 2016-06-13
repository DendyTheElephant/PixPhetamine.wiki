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
Please, don't use names like `pxInt a;` even in formulas, prefer explicit and long names! (Math language is very poor documented and typed with too much of obscure syntax!!!)

## Aliases
The use of basic types is prohibited: size in memory of int/float or whatsoever is platform dependent, so instead better use non standard types like GLint from openGL (fixed-size and implicit casting) or from glm! 
Aliases are also used (defined in HInternalTypes.h), to prevent multiple modifications if type implementation will change along time.
Use of STL templates is ok and strongly recommended by the way!
`pxVec3f MatPhetamine::normalize(pxVec3f const& vector)` is actually function pointer to `vec3<float> glm::normalize(vec3<float>)` So if the implementation of overused function may change, prefer create and use a reference of core function and write it in HInternalTypes.h!

## Loops

# Examples
