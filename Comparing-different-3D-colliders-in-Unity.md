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

During these tests, 1000 frames will be recorded for the FPS and the frame length (in seconds) during the frame. For example, recorded frame number 83 could have an FPS of 376.985 and a frame length of 0.02671 seconds. All this data will be stored in a .csv file. After a test is done, the average FPS and frame length will be calculated and that data will be stored in a different .csv file for an easy overview of all the tests.

## Results
### Test 0: Base test without any objects and colliders
![BaseTestFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/b0659056-c247-43a1-b185-7d75d17fcd31)
![BaseTestFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/3526ef2d-d9c0-4936-aa9b-58a6c02ff77b)

### Test 1: Cube with Unity box collider
![Test1AverageFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/b6440d14-d198-47e3-a9df-03be9b18fb24)
![Test1AverageFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/587aec59-ce35-463f-a073-e212db4c808a)

### Test 2: Sphere with Unity sphere collider

### Test 3: Cube with custom AABB collision detection
![Test3AverageFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/60749bd5-3645-4923-a8ed-05bc92e13a65)
![Test3AverageFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/c0b076ba-a4a0-43dc-92a8-bad495bee28c)

### Test 4: Sphere with custom sphere collision detection

# Analysis

# Conclusion

# Tutorials
* [Exporting Data to Excel](https://www.youtube.com/watch?v=sU_Y2g1Nidk&t)
* [Custom Inspector Unity documentation](https://docs.unity3d.com/Manual/editor-CustomEditors.html)
# Sources
* [https://docs.unity3d.com/Manual/CollidersOverview.html](https://docs.unity3d.com/Manual/CollidersOverview.html)