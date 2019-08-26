# Welcome to the tdjd-ship wiki!

##Remote-controlled ship requirements

We'll work on a variation of a well-known kata called Mars Rover, originally published in Dallas Hack Club (http://dallashackclub.com/rover).

Imagine that a naval ship is placed somewhere on Earth's seas. Since this is the 21st century, we can control that ship remotely.

Our job will be to create a program that can move the ship around the seas.
Since this is a TDD book and the subject of this chapter is unit tests, we'll develop an application using a TDD approach with the focus on unit tests. In the previous course, Red-Green-Refactor – From Failure Through Success until Perfection, you learned the theory and had practical experience with the Red-Green-Refactor procedure. We'll build on top of that and try to learn how to employ unit testing effectively. Specifically, we'll try to concentrate on a unit we're developing and learn how to isolate and ignore dependencies that a unit might use. Not only that, but we'll try to concentrate on one requirement at a time. For this reason, you were presented only with high-level requirements; we should be able to move the remote-controlled ship, located somewhere on the planet, around.

To make things easier, all the supporting classes have been already made and tested. This will allow us to concentrate on the main task at hand and, at the same time, keep this exercise concise. 

## Helper Classes

Imagine that a colleague of yours started working on this project. He's a good programmer and a TDD practitioner, and you trust his abilities to have good test code coverage. In other words, you can rely on his work. However, that colleague did not finish the application before he left for his vacations and it's up to you to continue where he stopped. He created all the helper classes: Direction, Location, Planet, and Point. You'll notice that the corresponding test classes are there as well. They have the same name as the class they're testing with the Test suffix (that is, DirectionTest).

On top of the helper classes, you'll find the Ship (implementation) and ShipSpec (specifications/tests) classes. We'll spend most of our time in those two classes.

Since we already learned that tests are not only used as a way to validate the code, but also as executable documentation, from this moment on, we'll use the phrase specification or spec instead of test.

## Requirements / Branches

### Requirement 01 - Location – starting point and orientation

We need to know what the current location of the ship is in order to be able to move it. Moreover, we should also know which direction it is facing: north, south, east, or west. Therefore, the first requirement is the following:

*You are given the initial starting point (x, y) of a ship and the direction (N, S, E, or W) it is facing.*

Before we start working on this requirement, let's go through the helper classes that can be used. The Point class holds the x and y coordinates. Similarly, we have the Direction enum class with enum values. Finally, there is the Location class that requires both of those classes to be passed as constructor arguments.

Knowing this, it should be fairly easy to write a test for this first requirement.

### Req2 – forward and backward moves
Now that we know where our ship is, let's try to move it. To begin with, we should be able to go both forwards and backwards.

*Implement commands that move the ship forwards and backwards (f and b).*

The Location helper class already has the forward and backward methods that implement this functionality.

### Req3 left rigth – rotating the ship
Moving the ship only back and forth won't get us far. We should be able to change the direction by rotating the ship to the left or right as well.

*Implement commands that turn the ship left and right (l and r).*

After implementing the previous requirement, this one should be very easy since it can follow the same logic. The Location helper class already contains the turnLeft and turnRight methods that perform exactly what is required by this requirement. All we need to do is integrate them into the Ship class.
