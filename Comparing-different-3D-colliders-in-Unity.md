# Comparing different 3D colliders in Unity
# Introduction
When you are working on a 3D game in Unity that uses physics, it is important to understand how different colliders work and how they affect performance for your game. This is mainly important for optimizing your game as these colliders will take up a large amount of processing power. In Unity, collision detection is already handled by the engine itself, so a game developer will not have to do the math for the collision detection themselves.

The goal of the test is to find out the difference in performance between the collider components in Unity and self made collision detection. The test will be done with the primitive cube and sphere shapes, the box- and sphere collider components in Unity and custom AABB and sphere collision detection.

## Evaluation Proposal
I will be comparing different types of 3d colliders in Unity, to see how they affect the FPS using different parameters.

## Technical Details
* Unity version: 2021.3.15f1
* IDE: Visual Studio 2019

## PC Specs
* Cooler Master Hyper 212 EVO
* Gigabyte GeForce GTX 1070 G1 Gaming
* Intel Core i5 8600K
* MSI Z370-A PRO
* Samsung 850 EVO 250GB
* Western Digital Blue WD10EZEX 1TB
* Seasonic M12II EVO 620W

# Method

# Testing
In total, four tests will be conducted. One test per collision type (Unity box collider, Unity sphere collider, custom AABB, and custom sphere collision). The Unity box collider and custom AABB will be tested on 3D cubes, and the Unity sphere collider and custom sphere collision will be tested on 3D spheres.

***

## First Tests

### Test 1
* Amount of objects: 2
* Type of object: Cube
* Type of collider: Box Collider

### Test 2
* Amount of objects: 50
* Type of object: Cube
* Type of collider: Box Collider

### Test 3
* Amount of objects: 100
* Type of object: Cube
* Type of collider: Box Collider

### Test 4
* Amount of objects: 500
* Type of object: Cube
* Type of collider: Box Collider

### Test 5
* Amount of objects: 1000
* Type of object: Cube
* Type of collider: Box Collider
# Analysis

# Conclusion

# Tutorials
* [Exporting Data to Excel](https://www.youtube.com/watch?v=sU_Y2g1Nidk&t)
* [Custom Inspector Unity documentation](https://docs.unity3d.com/Manual/editor-CustomEditors.html)
# Sources
* [https://docs.unity3d.com/Manual/CollidersOverview.html](https://docs.unity3d.com/Manual/CollidersOverview.html)