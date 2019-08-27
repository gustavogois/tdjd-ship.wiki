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

### Req4 – commands

Everything we have done so far was fairly easy since there were helper classes that provided all the functionality. This exercise was to learn how to stop attempting to test the end outcome and focus on a unit we're working on. We are building trust; we had to trust the code done by others (the helper classes).

Starting from this requirement, you'll have to trust the code you wrote by yourself. We'll continue in the same fashion. We'll write specifications, run tests, and see them fail; we'll write implementations, run tests, and see them succeed; finally, we'll refactor if we think the code can be improved. Continue thinking how to test a unit (method) without going deeper into methods or classes that the unit will be invoking.

Now that we have individual commands (forwards, backwards, left, and right) implemented, it's time to tie it all together. We should create a method that will allow us to pass any number of commands as a single string. Each command should be a character with f meaning forwards, b being backwards, l for turning left, and r for turning right.

*The ship can receive a string with commands (lrfb, which are equivalent to left, right, forwards, and backwards).*

### Req 5 wrap – representing spheric maps

Earth is a sphere, as is any other planet. When Earth is presented as a map, reaching one edge wraps us to another; for example, when we move east and reach the furthest point in the Pacific Ocean, we are wrapped to the west side of the map and we continue moving towards America. Furthermore, to make the movement easier, we can define the map as a grid. That grid should have length and height expressed as an x-axis and y-axis. That grid should have maximum length (x) and height (y).

*Implement wrapping from one edge of the grid to another.*

### Req 6 obstacles - detecting obstacles
We're almost done. This is the last requirement.

Even though most of the Earth is covered in water (approximately 70%), there are continents and islands that can be considered as obstacles for our remotely-controlled ship. We should have a way to detect whether our next move would hit one of those obstacles. If such a thing happens, the move should be aborted and the ship should stay on the current position and report the obstacle.

*Implement surface detection before each move to a new position. If a command encounters a surface, the ship aborts the move, stays on the current position, and reports the obstacle.*

The specifications and the implementation of this requirement are very similar to those we did previously, and we'll leave that to you.

Here are a few tips that can be useful:

- The Planet object has the constructor that accepts a list of obstacles.
Each obstacle is an instance of the Point class.
- The location.foward and location.backward methods have overloaded versions that accept a list of obstacles. They return true if a move was successful and false if it failed. Use this Boolean to construct a status report required for the Ship.receiveCommands method.
- The receiveCommands method should return a string with the status of each command. 0 can represent OK and X can be for a failure to move (00X0 = OK, OK, Failure, OK).