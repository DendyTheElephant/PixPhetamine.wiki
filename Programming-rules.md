![ClarityComesFirst.jpg](https://bitbucket.org/repo/na6B6g/images/1990121355-ClarityComesFirst.jpg)

# 1 - Clarity comes first
## 1.1 Philosophy
Use of STL templates is ok and strongly recommended by the way!  

## 1.2 Aliases
The use of basic types is prohibited: size in memory of int/float or whatsoever is platform dependent, so instead better use non standard types like GLint from openGL (fixed-size and implicit casting) or from glm!  
Aliases are also used (defined in HInternalTypes.h), to prevent multiple modifications if type implementation will change along time.  
`pxVec3f MatPhetamine::normalize(pxVec3f const& vector)` is actually function pointer to `vec3<float> glm::normalize(vec3<float>)` So if the implementation of overused function may change, prefer create and use a reference of core function and write it in HInternalTypes.h!  

## 1.3 Using Map/Enum to name elements inside containers



# 2 - General naming rules
## 2.1 Files naming:  
&nbsp;&nbsp;&nbsp;**~** : Not a OO style file, functional programming (or static functions only) Ex. Utility  
**U~** : Unique instance class only (Singleton pattern) Ex. UCoreEngine have only one instance in this project  
**C~** : Standard class (can be instantiated, destroyed, inherited...) Ex. CCamera is classic OO class  
**H~** : Header declarations only (short files with compile-time initialization) Ex. HInternalTypes references aliases  

|Prefix | Meaning | Example |
| ----- | ------- | ------- |
| **U~** | Unique instance class only (Singleton pattern) | UCoreEngine have only one instance in this project |
| **C~** | Standard class (can be instantiated, destroyed, inherited...) | CCamera is classic OO class |
| **H~** | Header declarations only (short files with compile-time initialization) | HInternalTypes references aliases |

## 2.2 Classes/Structures naming:
Mostly like files naming  
**U~** : Unique instance class only (Singleton pattern) Ex. UCoreEngine have only one instance in this project  
**C~** : Standard class (can be instantiated, destroyed, inherited...) Ex. CCamera is classic OO class  
**S~** : Standard structure.  
**E~** : Enumeration collection.  

## 2.2 Variables naming:
Think about IntelliSense...  
**a_~** : Argument. In functions, name the arguments with this prefix (**In source .cpp files only!!!** use the same name in the header declarations without the prefix)  
**m_~** : Member class variable (as french "attributs"). Each this->var must beginning with m_!  

:no_entry: Please, don't use names like `pxInt a;` even in formulas, prefer explicit and long names!  
(Math language is very poorly documented/typed with too much of obscure syntax!!!)

# 3 - Optimization (compiler friendly)
## 3.1 Functions
