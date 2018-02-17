Welcome to the xr-workshop wiki!

# Format

2 afternoon's (1400-1900)

+ Day 1: All unity, in G2 on individual machines
+ Day 2: Vive examples and AR stuff, mostly. 50% working in ar 50% working with vr, switch half way through. 

# Materials

Peeps must install a specific version of Unity onto their computer to take part before they arrive at the first workshop.

Peeps bring your Arduino!

Need some USB webcams for AR

Few computers with vive's

# Goals

**Working knowledge**: Give you a working knowledge of Unity 3D

**API awareness**: Knowing what tools are good for what

**Mixed Reality**: Highlight how Unity can work across many versions of MR
+ Physical Computing (PC) 
+ Augmented Reality (AR)
+ Augmented Virtuality (AV)
+ Virtual Reality (VR)

**UxD**: Designing from an experiential perspective, both for yourself and your users
	
# Topics

Intro to unity - slides done, examples made
+ Exploring the Unity User Interface
+ Using Game Objects and Assets
+ Managing Projects and Assets
+ Assembling a Scene
+ Simple VR camera and player
+ Moving objects with “Tweens”
+ Basic Scripting
+ Basic Building and Deploying the Game

Advanced topics in Unity
+ [Animation curves](https://docs.unity3d.com/Manual/AnimationSection.html)
+ [Timeline](https://docs.unity3d.com/Manual/TimelineOverview.html)
+ Lighting - started reading, no examples yet
+ Shaders and Image effects?
+ Navigation and Pathfinding?
+ [Interactive cloth](https://docs.unity3d.com/460/Documentation/Manual/class-InteractiveCloth.html): [tut1](https://www.polygon-treehouse.com/blog/2017/8/4/howtoponcho), [tut2](http://jeffhuigames.com/blog/2016/5/18/tutorial-simple-interactable-cloth-in-unity), [gpu cloth asset](https://assetstore.unity.com/packages/tools/physics/gpu-cloth-tool-79734)
+ Video player
+ Audio

PC - Using unity to work with Arduino as input or output, not using embodied display HMD/HWD. [This example is not unity but good to get peoples ideas going](http://www.kentcaldwell.com/postdigitallands.html), more common examples would be [doing stuff with robots](https://www.youtube.com/channel/UC3KEoMzNz8eYnwBC34RaKCQ), [weird controller](http://aipanic.com/projects/wobbler), [NIME](https://www.youtube.com/watch?v=eTSNJPs8OH8) or [triggering events for audio, display, or projection](https://vimeo.com/170547196).

AR - [vuforia smaples](https://developer.vuforia.com/downloads/samples). Stuff [putting dicks on sculptures ar](https://vimeo.com/170547196)

AV - Using Arduino to do physical stuff with VR, [real sound triggering in VR](https://vimeo.com/107016236)

VR - 
+ tilt brush 2 unity workflow?
+ [play 360 video](https://unity3d.com/solutions/360video)

## Resources
[Notts Uni module on MR](http://www.cs.nott.ac.uk/~pszmw/G54MXR/)

[Code group AR.js workshop](https://github.com/codekitchensd/2017-09-14-web-augmented-reality)

[NYU Course on PC](https://itp.nyu.edu/physcomp/lessons/)

Arduino w Unity stuff: [Open code and tutorial](https://www.alanzucconi.com/2015/10/07/how-to-integrate-arduino-with-unity/), [ArdUnity](https://assetstore.unity.com/packages/tools/input-management/ardunity-basic-60643), [Uniduino](https://assetstore.unity.com/packages/tools/input-management/uniduino-arduino-for-unity-6804),

Portals for VR: [Pricy asset](https://assetstore.unity.com/packages/tools/particles-effects/portalkit-pro-vr-and-mobile-supported-81638)

[XR Best Practises](https://library.vuforia.com/content/vuforia-library/en/articles/Best_Practices/Best-practices-for-hybrid-VRAR-experiences.html)

# Project ideas

Tank wars in AV - A marker driving content in a virtual world. The velocity of the puck breaks a spring joint to release itself to score a goal. Use the Jelly Cube as the object.

# Updates

Coroutine in intro-2-unity - make it have multiple yield

Turn mobile vr in non-mobile vr - vive based

# Tasks

Make git for MATXR 

make wiki in git, use pages for topics

# Gotchas

PC - Edit -> Project Settings -> Optimization -> API Compatibility Level make sure you select .NET 2.0, not .NET subset