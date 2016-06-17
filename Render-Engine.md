![LowPoly.png](https://bitbucket.org/repo/na6B6g/images/3363935180-LowPoly.png)

> "What is an engine?  
Programmer's view: – A complex set of software modules, painstakingly created to enable accurate real-time rendering of large sets of 3D-data on our target platform(s)  
Artist's view: – A black box created by incomprehensible, color blind geeks, that somehow always renders my artwork incorrectly"  
[Camilla Berglund](http://www.elmindreda.org/lectures/opengl-lecture2.pdf)


___
##### Table of Contents  
[1 - Will look like](#1-will-look-like)  
[2 - Philosophy](#2-philosophy)  
[3 - Architecture](#3-architecture)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.1 Display specifications](#31-display-specifications)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.2 Scene rendering specifications](#32-scene-rendering-specifications)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.1 Materials, textures and buffers](#321-materials-textures-and-buffers)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.2 Static objects: Instancing](#322-static-objects-instancing)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.3 Entities and dynamic elements](#323-entities-and-dynamic-elements)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.4 Animations](#324-animations)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.2.5 Particle Systems](#325-particle-systems)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.3 Post process specifications](#33-post-process-specifications)  
[4 - Features](#4-features)  
&nbsp;&nbsp;&nbsp;&nbsp;[4.1 Mesh loader](#41-mesh-loader)  
&nbsp;&nbsp;&nbsp;&nbsp;[4.2 Post process effects](#42-post-process-effects)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.1 Deferred shading](#421-deferred-shading)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.2 HDR illumination](#422-hdr-illumination)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.3 BRDF](#423-brdf)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.4 Soft shadows](#424-soft-shadows)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.5 Blur and downsampling](#425-blur-and-downsampling)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.6 Bloom and Godrays](#426-bloom-and-godrays)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.7 Depth of field](#427-depth-of-field)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.8 SSAO](#428-ssao)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.9 Multi Sampling Anti Aliasing](#429-multi-sampling-anti-aliasing)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.10 Shockwaves, RGBSplit and other cool effects](#4210-shockwaves-rgbsplit-and-other-cool-effects)  
&nbsp;&nbsp;&nbsp;&nbsp;[4.3 Procedural stuff](#43-procedural-stuff)  
&nbsp;&nbsp;&nbsp;&nbsp;[4.4 Backed Global Illumination](#44-backed-global-illumination)  
___

# 1 - Will look like
Low Poly design:  
![snake.png](https://bitbucket.org/repo/na6B6g/images/3851180279-snake.png)
Low poly, (easy model creation) with tons of post-processing effects, will run like hell :suspect:    

Power to the shaders:  
[GI low-poly style with shaders](https://www.youtube.com/watch?v=gU4ntL83ET8)  
[With a few blurring passes](https://www.youtube.com/watch?v=jY9zvPPh95M)  

Easy to use style:  
[Textured low-poly](https://www.youtube.com/watch?v=ojU_P3jdeqw)  

Other indie gems of simplicity and gorgeousness (Simple geometry and fancy):  
[Rendering engine from Indie Master](https://www.youtube.com/watch?v=9ytwNUMdbcE)  
[Other masterpiece of purity](https://www.youtube.com/watch?v=mU3nNT4rcFg)  
(Think about WoW... it's very low designed meshes... but it looks awersome)  

# 2 - Philosophy
Quick and **simple** introduction to Render Engines [here](http://www.elmindreda.org/lectures/opengl-lecture2.pdf)  
OpenGL/SDL because cross platform (Unix gaming power :penguin:)  

## 2.1 Low Level Wrapping Rendering

# 3 - Architecture 
We can split the render process in three main categories:  
  
* **Display** will initialize the Window (SDL API) with a correct GL context and will check the configuration of the platform, and adapt to it. In this part we can establish main parameters for the rendering like use of VSync, screen dimensions and texture dimensions (maybe from a configuration file?).  
  
* **Level/Scene rendering** will be in charge of storing the meshes, and render the 3D geometry from the main camera. This is the smartest part of the rendering engine, because we have to think about some tricks to render the geometry from the locations of the instances of objects of the Game Engine. We need to render the scene with different methods because of batching, we will handle static objects in a different way of dynamic objects or animated objects or particle systems rendering...  
  
* **Post process pipeline** will handle deferred lights in the scene, and fancy post process effects. With use of a sets of frame buffers and shaders, hight level of modularity will be provided. The precise description of this pipeline and the different effects will be described in Features section below.

## 3.1 Display specifications
Configuration here

## 3.2 Scene rendering specifications
Batching, Atlases: CPU -> GPU
### 3.2.1 Materials, textures and buffers
### 3.2.2 Static objects: Instancing
### 3.2.3 Entities and dynamic elements
### 3.2.4 Animations
### 3.2.5 Particle Systems

## 3.3 Post process specifications
Pipeline design

# 4 - Features
## 4.1 Mesh loader
## 4.2 Post process effects
### 4.2.1 Deferred shading
### 4.2.2 HDR illumination
### 4.2.3 BRDF
### 4.2.4 Soft shadows
### 4.2.5 Blur and downsampling
### 4.2.6 Bloom and Godrays
### 4.2.7 Depth of field
### 4.2.8 SSAO
### 4.2.9 Multi Sampling Anti Aliasing
### 4.2.10 Shockwaves, RGBSplit and other cool effects
## 4.3 Procedural stuff
## 4.4 Backed Global Illumination