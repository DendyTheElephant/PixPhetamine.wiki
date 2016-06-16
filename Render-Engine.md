> What is an engine?  
Programmer's view: – A complex set of software modules, painstakingly created to enable accurate real-time rendering of large sets of 3D-data on our target platform(s)  
Artist's view: – A black box created by incomprehensible, colour blind geeks, that somehow always renders my artwork incorrectly  
[Camilla Berglund](http://www.elmindreda.org/lectures/opengl-lecture2.pdf)

##### Table of Contents  
[Will look like](# Will look like)  

# Will look like
Low Poly design:  
![LowPolyIs.jpg](https://bitbucket.org/repo/na6B6g/images/4139617683-LowPolyIs.jpg)
Low poly, (easy model creation) with tons of post-processing effects, will run like hell :yum:  

Powers to the shaders:  
[GI low-poly style with shaders](https://www.youtube.com/watch?v=gU4ntL83ET8)  
[With a few blurring passes](https://www.youtube.com/watch?v=jY9zvPPh95M)  

Easy to use style:  
[Textured low-poly](https://www.youtube.com/watch?v=ojU_P3jdeqw)  

Other indie gems of simplicity and gorgeousness (Simple geometry and fancy):  
[Rendering engine from Indie Master](https://www.youtube.com/watch?v=9ytwNUMdbcE)  
[Other masterpiece of purity](https://www.youtube.com/watch?v=mU3nNT4rcFg)  
(Think about WoW... it's very low designed meshes... but it looks awersome)  

# Philosophy
Quick and **simple** introduction to Render Engines [here](http://www.elmindreda.org/lectures/opengl-lecture2.pdf)  
OpenGL/SDL because cross platform (Unix gaming power)  

## Low Level Wrapping Rendering

# Architecture 
We can split the render process in three main categories:  
  
**Display** will initialize the Window (SDL API) with a correct GL context and will check the configuration of the platform, and adapt to it. In this part we can establish main parameters for the rendering like use of VSync, screen dimensions and texture dimensions (maybe from a configuration file?).  
  
**Level/Scene rendering** will be in charge of storing the meshes, and render the 3D geometry from the main camera. This is the smartest part of the rendering engine, because we have to think about some tricks to render the geometry from the locations of the instances of objects of the Game Engine. We need to render the scene with different methods because of batching, we will handle static objects in a different way of dynamic objects or animated objects or particle systems rendering...  
  
**Post process pipeline** will handle deferred lights in the scene, and fancy post process effects. With use of a sets of frame buffers and shaders, hight level of modularity will be provided. The precise description of this pipeline and the different effects will be described in Features section below.

## Display specifications
Configuration here

## Scene rendering specifications
Batching, Atlases: CPU -> GPU
### Materials, textures and buffers
### Static objects: Instancing
### Entities and dynamic elements
### Animations
### Particle Systems

## Post process specifications
Pipeline design

# Features
## Mesh loader
## Post process effects
### Deferred shading
### HDR illumination
### BRDF
### Soft shadows
### Blur and downsampling
### Bloom and Godrays
### Depth of field
### SSAO
### Multi Sampling Anti Aliasing
### Shockwaves, RGBSplit and other cool effects
## Procedural stuff
## Backed Global Illumination