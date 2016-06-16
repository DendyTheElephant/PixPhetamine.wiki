![Architecture.png](https://bitbucket.org/repo/na6B6g/images/2825916946-Architecture.png)

> A good designed code is like:  
"The kind of codebase that feels like a perfectly appointed luxury hotel festooned with concierges waiting eagerly on your every whim."  
[Robert Nystrom](http://gameprogrammingpatterns.com/architecture-performance-and-games.html)

# Ideas
[Game Design Patterns](http://gameprogrammingpatterns.com/contents.html)  
Specific Render engine modern patterns (See Render Engine section)  
And of course more general patterns (Gang of four)  

# Current Architecture
## Using namespaces
First of all, the code is divided into packages. In C++ this notion doesn't really exists, so we're going to use Namespaces! Even it's not made for this purpose, the namespaces provides a way to manage structural hierarchy and visibility in the code, plus it works good with the Doxygen doc.  
So these are the structures of our architecture:  
  
TODO: Put some links to the doc namespaces!  
**PixPhetamine** *// Rendering engine*  
&nbsp;&nbsp;&nbsp;&nbsp;**LowLevelWrapper** *// Set of abstractions of the OpenGL3.3/SDL2 API*  
&nbsp;&nbsp;&nbsp;&nbsp;**PostProcess** *// Post processing module*  
&nbsp;&nbsp;&nbsp;&nbsp;**SceneRendering** *// All that we need to render the scenes*  
**MatPhetamine** *// Math utilities*  
**GemPhetamine** *// Game Engine*  
**Utility**  
# Choices