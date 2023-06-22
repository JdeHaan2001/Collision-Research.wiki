# Comparing different 3D colliders in Unity
# Introduction
When you are working on a 3D game in Unity that uses physics, it is important to understand how different colliders work and how they affect performance for your game. This is mainly important for optimizing your game as these colliders will take up a large amount of processing power. In Unity, collision detection is already handled by the engine itself, so a game developer will not have to do the math for the collision detection themselves.

The goal of the test is to find out the difference in performance between the collider components in Unity and self made collision detection. The test will be done with the primitive cube and sphere shapes, the box- and sphere collider components in Unity and custom AABB and sphere collision detection.

## Evaluation Proposal
I will be comparing different types of 3d colliders in Unity, to see how they affect the FPS using different parameters.

## Technical Details
* Unity version: 2021.3.15f1
* IDE: Visual Studio 2019

### PC Specs
* Cooler Master Hyper 212 EVO
* Gigabyte GeForce GTX 1070 G1 Gaming
* Intel Core i5 8600K
* MSI Z370-A PRO
* Samsung 850 EVO 250GB
* Western Digital Blue WD10EZEX 1TB
* Seasonic M12II EVO 620W

# Colliders
## Unity Colliders
Unity colliders are one of the many different types of components in Unity. These collider components handle the collision detection between objects which also have a collider component attached to them. The colliders handle collision detection in the physics engine of Unity. For that reason, a Rigidbody component must also be attached to the game object.

Unity has a lot of different types of colliders, for 3D the most commonly used colliders are: Box, sphere, capsule, and mesh colliders. The first three are often called primitive colliders and they will maintain specific shapes (box, sphere, and capsule shapes). A mesh collider works differently than the primitive colliders, because the mesh collider can be customized to a specific shape depending on the mesh of the object. Using the mesh collider will give you more precise collision detection, however it is more performance heavy.

## AABB
Axis-Aligned Bounding Boxes (AABB) collision detection is one of the easiest algorithms to determine if two (or more) game objects are overlapping or not. The collision detection consist of wrapping game objects in a non-rotated box and checking the position of these boxes to see if they are overlapping or not. This collision detection method is axis-aligned because the collider box is not rotated, so the edges of the box are always aligned with the x, y, or z axis.

## Sphere
Sphere collision detection is maybe one of the perhaps the easiest method for detecting if a collision happened. A big difference between sphere collision detection and AABB is that spheres are invariant to rotation. For example, there is a cube in a scene and it is rotated 37 degrees on the y-axis the sphere collider does not change. A downside to sphere collision detection is that if works the best if the object itself is spherical. If a cube would use sphere collision detection, it will be less accurate than using AABB collision detection.

# Testing
In total, four tests will be conducted. One test per collision type (Unity box collider, Unity sphere collider, custom AABB, and custom sphere collision). The Unity box collider and custom AABB will be tested on 3D cubes, and the Unity sphere collider and custom sphere collision will be tested on 3D spheres.

During these tests, 1000 frames will be recorded for the FPS and the frame length (in seconds) during the frame. For example, recorded frame number 83 could have an FPS of 376.985 and a frame length of 0.02671 seconds. All this data will be stored in a .csv file. After a test is done, the average FPS and frame length will be calculated and that data will be stored in a different .csv file for an easy overview of all the tests.

## Results
### Test 0: Base test without any objects and colliders
![BaseTestFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/b0659056-c247-43a1-b185-7d75d17fcd31)
![BaseTestFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/3526ef2d-d9c0-4936-aa9b-58a6c02ff77b)

### Test 1: Cube with Unity box collider
![Test1AverageFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/7ee2426e-db75-47c7-ae31-6a8cd733f5da)
![Test1AverageFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/c72d0c85-c766-45a0-8b89-36d34aa0569b)

### Test 2: Sphere with Unity sphere collider
![Test2AverageFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/234846f5-8faa-44d6-b93b-48b3eb249bd9)
![Test2AverageFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/ced77c97-fc9e-488b-9d80-cc956356d63a)

### Test 3: Cube with custom AABB collision detection
![Test3AverageFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/16daf061-9c02-4944-a9c6-893a12e84de9)
![Test3AverageFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/5fb0c3be-1bb4-41a7-86bf-86ebecadb2fd)

### Test 4: Sphere with custom sphere collision detection
![Test4AverageFPS](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/90da5064-f139-41c9-8fac-b275e270cc78)
![Test4AverageFrameLength](https://github.com/JdeHaan2001/Collision-Research/assets/43623290/3a7011e7-4560-42b7-893e-5612c8f2e8ea)

# Analysis
## Base Test
The base test was a test done to set a baseline for the other tests. The scene, in this test, was empty so there were no objects or colliders so that a good base FPS and frame length could be measured.

The base test had an average FPS of 387.2052 frames and an average frame length of 0.002628 seconds.

## Test session 1
In the first test cubes with the Unity box collider were used. What can be notices in the test results, is that in the first 3 frames the FPS was almost never above 100 frames. Even if it did go over 100 frames it was only by a couple of frames more.

### Average FPS
Looking at the first three tests with 2, 50, and 100 objects you can see that the average FPS stays about the same. There is a difference of about 2 frames between the average FPS with 2 objects and with 100 objects. In test four the FPS drops with about 25 FPS and in test five the FPS drops even further with about 32 frames, compared to test number four.

These results are to be expected, the more colliders in the scene the more the performance drops. What was quite interesting, is that the difference between 2 objects in the scene and 1000 objects, is that there is only a drop of 60 FPS. It could have been speculated that there would be a bigger drop in FPS, since 1000 objects would take up a lot of processing power of a computer.

### Average Frame Length
This result is about the same as the average FPS. The first three tests with two, 50, and 100 objects only have a small difference in frame length. Again, a more noticeable difference can bee seen with test four where there are 500 objects in the scene. The difference in average frame length in test one and five are not that big since it is only a difference of 0.0006 seconds.

## Test session 2

### Average FPS
This test result was quite surprising. In the second test with 50 objects, the average FPS is more than 50 frames lower than the first test and it is 36 frames lower than the third test. At the beginning of testing it was assumed that the average FPS would be a little bit lower with a difference of maybe 5 fps, so it is surprising that the second test had an average FPS that was 50 frames lower than the first test.

The result of the last two test was as expected an basically the same as with test session 1. The average FPS went down noticeably when there were 500 and 1000 objects in the scene.

### Average Frame Length
The average frame length has the same result as the average FPS of the first test. The frame length went up with about 0.0004 seconds in the second test with 50 objects in the scene and it went down again in the third test with 100 objects in the scene.

## Test session 3
### Average FPS
The results of test session three were super surprising. At the beginning of testing it was not hypothesized that there would be such a big drop in FPS in the second test with 50 cubes in the scene. In the third test, the average FPS dropped even further to about 125 frames per second. In the last two tests the average FPS was not even above 10. Before the hypothesis was made that the average FPS would indeed drop, but it was not expected to drop from 360 FPS to barely 2 FPS.

### Average Frame Length
The average frame length also confirms that there was a huge drop in FPS. In the last test with 1000 objects, the average frame length was just a little bit more than 0.5 seconds. It took about 15 minutes for this test to be done, since 1000 frames had to be recorded.

## Test session 4
### Average FPS
The test results of this test session was to be expected after doing the third test session. The results are very similar to the third test session, only in this test session the results were a little bit better. The average FPS in the first test was 371 frames and the results in the last test were 2.08 frames per second. This again shows how performance heavy the custom collision detection is compared to the built in Unity collider components.

### Average Frame Length
Again, the average frame length is conform with the average FPS. The more objects in the scene, the longer the frame length. The frame length went from 0.0027 seconds in the first test to 0.4804 seconds in the last test.

# Conclusion
Based on the results from 21 tests from four test sessions, one can conclude that the Unity colliders are more efficient than custom scripts with simple custom made AABB or Sphere colliders. There are still a lot of ways to improve the custom collision detection scripts. For example, by improving the way the script get references to all the other objects it needs to check for a collision, and the script can also be improved by checking if there is already a check for collision. That way it would reduce the amount of needed collision checks, since two objects would not both check for a collision but only one would.

# Excel Documents
## Base Test
[Base Test.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834250/Base.Test.csv)

## Test 1
[CubeUnityColliderTest1.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834252/CubeUnityColliderTest1.csv)
[CubeUnityColliderTest2.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834253/CubeUnityColliderTest2.csv)
[CubeUnityColliderTest3.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834254/CubeUnityColliderTest3.csv)
[CubeUnityColliderTest4.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834255/CubeUnityColliderTest4.csv)
[CubeUnityColliderTest5.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834256/CubeUnityColliderTest5.csv)

## Test 2
[SphereUnityColliderTest1.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834260/SphereUnityColliderTest1.csv)
[SphereUnityColliderTest2.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834261/SphereUnityColliderTest2.csv)
[SphereUnityColliderTest3.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834262/SphereUnityColliderTest3.csv)
[SphereUnityColliderTest4.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834263/SphereUnityColliderTest4.csv)
[SphereUnityColliderTest5.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834264/SphereUnityColliderTest5.csv)

## Test 3
[CubeCustomAABBTest1.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834269/CubeCustomAABBTest1.csv)
[CubeCustomAABBTest2.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834270/CubeCustomAABBTest2.csv)
[CubeCustomAABBTest3.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834272/CubeCustomAABBTest3.csv)
[CubeCustomAABBTest4.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834273/CubeCustomAABBTest4.csv)
[CubeCustomAABBTest5.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834274/CubeCustomAABBTest5.csv)

## Test 4
[SphereCustomCircleTest1.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834278/SphereCustomCircleTest1.csv)
[SphereCustomCircleTest2.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834281/SphereCustomCircleTest2.csv)
[SphereCustomCircleTest3.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834282/SphereCustomCircleTest3.csv)
[SphereCustomCircleTest4.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834283/SphereCustomCircleTest4.csv)
[SphereCustomCircleTest5.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834284/SphereCustomCircleTest5.csv)

## Test Overview
[TestOverview.csv](https://github.com/JdeHaan2001/Collision-Research/files/11834285/TestOverview.csv)

# Tutorials
* [Exporting Data to Excel](https://www.youtube.com/watch?v=sU_Y2g1Nidk&t)
* [Custom Inspector Unity documentation](https://docs.unity3d.com/Manual/editor-CustomEditors.html)
# Sources
* [https://docs.unity3d.com/Manual/CollidersOverview.html](https://docs.unity3d.com/Manual/CollidersOverview.html)
* [https://christopherhilton88.medium.com/colliders-and-triggers-in-unity-understanding-the-basics-7192714f3440#:~:text=Colliders%20are%20Components%20that%20are,one%20of%20the%20game%20objects.](https://christopherhilton88.medium.com/colliders-and-triggers-in-unity-understanding-the-basics-7192714f3440#:~:text=Colliders%20are%20Components%20that%20are,one%20of%20the%20game%20objects.)
* [https://docs.unity3d.com/560/Documentation/Manual/CollidersOverview.htmlhttps://docs.unity3d.com/560/Documentation/Manual/CollidersOverview.html](https://docs.unity3d.com/560/Documentation/Manual/CollidersOverview.html)
* [https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_collision_detection](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_collision_detection)