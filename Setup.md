# Robot Configuration
The first thing you'll need to do before getting started with BobTrajectory is to make sure you have a running drive train. Currently BobTrajectory requires the use of two TalonSRX's with the rest of your drive train motors controllers being slaved to them. You'll also need two encoders plugged into their respective TalonsSRX's. Finally you'll need a Pigeon IMU somewhere on your CAN network.

# Set up dependencies
1. Add the following to your `build.gradle`, This allows you to pull the dependencies needed from a github repository:

```
   repositories {
      jcenter()
      maven { url "https://jitpack.io" }
   }
```
2. Add this line to the dependencies block: 
```
    compile 'com.github.Team319:BobTrajectory:v1.0.0'
```

# Build project
Run the WpiLib : Build Robot Code command in VS Code. This will download the dependencies you just added to your project. These dependencies include the support for generating your paths and also the classes needed to run those paths.

# Generateing your first paths
Next we can generate out first paths. These will include a few tuning paths and an example path. Somewhere in your robot code create the following class:

```java
package com.team319;

import static java.util.Arrays.asList;

import java.util.ArrayList;
import java.util.List;

import com.team254.lib.trajectory.WaypointSequence.Waypoint;
import com.team319.trajectory.AbstractBobPathCreator;
import com.team319.trajectory.BobPath;
import com.team319.trajectory.SrxTranslatorConfig;

public class BobPathCreator extends AbstractBobPathCreator {

	private static double robotWidthInFeet = 33.0 / 12.0;
	private static double robotLengthInFeet = 39.0 / 12.0;

	// This point and points like it can be used when there are common starting locatons for the robot
	// Remember that paths should be generated from the center point of the robot
	private static Waypoint startingPoint = new Waypoint(robotLengthInFeet / 2.0, 45.5 / 12.0, 0, 0, 0);
	
	private SrxTranslatorConfig config = new SrxTranslatorConfig();
    
	public static void main(String[] args) {
		new BobPathCreator().generatePaths();
	}
	
	private BobPathCreator() {
		config.max_acc = 8.0; // Maximum acceleration in FPS
		config.max_vel = 10.0; // Maximum velocity in FPS
		config.wheel_dia_inches = 4.0;
		config.scale_factor = 1.0; // Used to adjust for a gear ratio and or distance tuning
		config.encoder_ticks_per_rev = 4096; // Count of ticks on your encoder
		config.robotLength = 39; // Robot length in inches, used for drawing the robot
		config.robotWidth = 33; // Robot width in inches, used for drawing the robot
		config.highGear = true;
	}

	@Override
	protected List<BobPath> getArcs() {
		List<BobPath> paths = new ArrayList<>();
		paths.addAll(getConfigArcs());
		paths.addAll(generateTeamArcs());
		return paths;
	}

	/**
	 * Use this method to generate team paths. You can create more methods like this one to organize your path, 
	 * just make sure to add the method call to the returned list in getArcs()
	 * @return the list of team paths to generate
	 */
	private List<BobPath> generateTeamArcs() {
		// Create a path with the name of "Example", this will generate a file named ExampleArc
		BobPath exampleArc = new BobPath(config, "Example");
		// Set the first point to the starating point, this be done with any of the addWaypoint methods
		// positive X is forward, positive Y is left, units are in feet and degrees
		exampleArc.addWaypoint(startingPoint);
		// Add the next point that 3 ft forward, and doesn't turn, it also has a max speed of 5 FPS, 
		// it will arrive at this location going 2 FPS
		exampleArc.addWaypointRelative(3, 0, 0, 2, 5);
		// Add the next point to be an additional 5 feet forward and 5 feet to the left with max speed of 2 FPS,
		// it  will arrive at this locaton going 0 FPS 
		exampleArc.addWaypointRelative(5, 5, 0, 0, 2);
		 
		return asList(exampleArc); // return asList(path1, path2, path3, ...);
	}
	
	
	/**
	 * Generate the configuration arcs, distance, turning, and speed
	 * DistanceScaling - This path will run 3 feet forward and stop. To tune this
	 * adjust the scaling factor until the robot stops at exactly 3 feet.
	 * TurnScaling - This path will run 3 feet forward and 3 feet to the left, this will 
	 * end at 90 degrees. This path can be used when tuning your heading loop for arc mode.
	 * SpeedTesting - This path will drive 3 feet forward and 3 feet to the left at 3 FPS,
	 * then drive another 3 feed forward and 3 feet to the left. This path will end with 
	 * the robot 6 feet to the left of it's starting position facing the oppostite direction.
	 */
	private List<BobPath> getConfigArcs() {
		BobPath distanceScaling = new BobPath(config, "DistanceScaling");
		distanceScaling.addWaypoint(new Waypoint(2, 13.5, 0, 0, 0));
		distanceScaling.addWaypointRelative(3, 0, 0, 0, 3);

		BobPath turnScaling = new BobPath(config, "TurnScaling");
		turnScaling.addWaypoint(new Waypoint(2, 13.5, 0, 0, 0));
		turnScaling.addWaypointRelative(3, 3, 89.99, 0, 3);

		BobPath speedTesting = new BobPath(config, "SpeedTesting");
		speedTesting.addWaypoint(new Waypoint(2, 13.5, 0, 0, 0));
		speedTesting.addWaypointRelative(3, 3, 89.99, 1, 3);
		speedTesting.addWaypointRelative(-3, 3, 89.99, 0, 1);

		return asList(distanceScaling, turnScaling, speedTesting);
	}
}
```
In this class you'll find the following:
* A main method - This is used for running the class and generating your path java classes.
* A constructor - In the example construct the configuration file that is used to describe the robot physically is set up.
* A `getArcs()` method - This is called from the generator to get the list of paths that are supposed to be generated.
* A 'getTeamArcs()' method - This is where you can set up your custom paths for your robot. It is only separated out of the `getArcs()` method for organization purposes.
* A `getConfigArcs` method - This is where the configuration paths are configured. There are 3 configuration paths that are used for tuning purposes. These are described in java doc for the method.


# Generate paths

Next we are ready to generate the default paths. To do this you'll run the `main` method in the `BobPathCreator` class you just created. When you run it you will see a window pop up that displays the four default paths in tabs. Clicking on each tab will display the paths on a field image.

![](https://i.imgur.com/zcWbEmu.png)

If you look at your code you'll also notice a new package (`frc.arcs`) with some files in it. These files are actually your path files. If you look at them you'll see a two dimensional array with a bunch of values that describe the position, velocity, heading, timing, and heading of the path for every 10ms of the path.


# Implement `FollowsArc`

Next you will need to update your drive train subsystem to implement the `FollowsArc` interface. This will give the `FollowArc` class access to your talons and the current robot position. Update your drive train subsystem header to implement the `FollowsArc` class.

``` java
public class Drivetrain extends Subsystem implements FollowsArc {
```
You will then need to implement the following methods:

``` java
  // This should return your left talon object
  @Override
  public TalonSRX getLeft() {
    return left; 
  }

  // This should return your right talon object
  @Override
  public TalonSRX getRight() {
    return right; 
  }

  // This should return the current value of your sum sensor that will be configured in a future step
  @Override
  public double getDistance() {
    return right.getPrimarySensorPosition(); 
  }
  
  // This should return the instance of your drive train
  @Override
  public Subsystem getRequiredSubsystem() {
    return this;
  }
```


# Configure drivetrain
1. Make sure the phases or your sensors and the directions of your motors are correct. When you give each side of the drive train a positive value they should both spin in a forward direction. 
```java
left.setSensorPhase(false);
right.setSensorPhase(false);
left.setInverted(true);
right.setInverted(false);
```

2. Setup the left talon's encoder to be it's primary sensor.

```java
left.configSelectedFeedbackSensor(FeedbackDevice.QuadEncoder, 0);
```

3. Set the left talon's polling rate to 5ms. This needs to be faster than the rate in which your profile processes trajectory points.

```java
left.setStatusFramePeriod(StatusFrame.Status_2_Feedback0, 5, 0);
```

4. Configure the right talon to look at the left talon as a remote sensor. Specifically remote sensor 0.

```java
right.configRemoteFeedbackFilter(left.getDeviceID(), RemoteSensorSource.TalonSRX_SelectedSensor, 0, 0);
```

5. Configure the right talon to look at the pigeon as a remote sensor. Specifically remote sensor 1.

```java
right.configRemoteFeedbackFilter(pigeon.getDeviceID(), RemoteSensorSource.GadgeteerPigeon_Yaw, 1, 0);
```

6. Configure the primary sensor of the right talon to be a sum sensor. This will average the two sides and tell us the position/speed of the overall robot.

```java
right.configSensorTerm(SensorTerm.Sum0, FeedbackDevice.RemoteSensor0, 0);
right.configSensorTerm(SensorTerm.Sum1, FeedbackDevice.QuadEncoder, 0);
right.configSelectedFeedbackSensor(FeedbackDevice.SensorSum, 0, 0);
right.configSelectedFeedbackCoefficient(0.5, 0, 0);
```

7. Configure the secondary sensor of the right talon to be the pigeon. 

```java
right.configSelectedFeedbackSensor(FeedbackDevice.RemoteSensor1, 1, 0);
right.configSelectedFeedbackCoefficient((3600.0 / 8192.0), 1, 0);
```
# Tuning
Tuning trajectories requires tuning of the PID constants for the motion profile, but also tuning the configuration of your trajectory.  Tuning the configuration ensures that there is a one-to-one relationship between the units in your trajectory, and what the bot does on the field.  Tuning the PID constants ensures that the bot can accurately follow the trajectories you define.

## Motion Profile Constants
1. Put the bot on blocks so the wheels are not touching the ground.
2. Follow CTRE's velocity tuning algorithm in the [SRX Software Reference Manual](https://github.com/CrossTheRoadElec/Phoenix-Documentation/raw/master/Talon%20SRX%20Victor%20SPX%20-%20Software%20Reference%20Manual.pdf).
3. This will get you close enough to follow the trajectories below.
4. If you have enough space, you can perform the CTRE velocity tuning algorithm with the bot on the ground for a closer F and P.

## Distance
1.  Configure the BobTrajectory with your best guesses for wheelbase and scale factor. Scale factor will be a value close to whatever gear ratio exists between your encoders and the wheel.
2.  Start the following command `new FollowArc(new DistanceScalingArc())`(I liked to start it as the autonomous command). The robot will drive 3' forward and stop.
3.  Mark where the robot starts, have the robot follow the trajectory, and mark where the robot ends.
4.  If the robot did not end 3 feet from its origin point, adjust the scale factor accordingly, regenerate the trajectory, and upload to the rio again.  Repeat the process until the robot drives 3 feet 3 times in a row.

## Angle
1. Start the following command `new FollowArc(new TurnScalingArc())`(I liked to start it as the autonomous command). The robot will drive 3' forward and 3' to the left and stop.
2. ADD IN PID TUNING FOR THE HEADING
3. Mark where the robot starts, have the robot follow the trajectory, and mark where the robot ends.
4. If the robot did not turn 90 degrees, adjust your PID values accordingly.  Repeat the process until the robot turns 90 degrees 3 times in a row.

## Fine Tuning Motion Profile Constants
1. Publish the velocity of the left and right sides of the drivetrain to smartdashboard
2. Have the robot follow the `DistanceScalingArc` trajectory, note the response in the plots on smart dashboard / shuffleboard.
3. Keep F from the CTRE tutorials above, increase P until the bot overshoots its target velocity a little, then increase D to smooth it back out.  Aim for as close to a trapezoidal velocity profile as possible.


# Creating your own paths
The best place to create your paths will be in `generateTeamPaths()`.

1. First you'll instantiate an instance of BobPath by passing in the config you set up and the name of the path. The path name will be the name of the java class appended with "Arc" when the path is generated.

```java
  BobPath exampleArc = new BobPath(config, "Example");
```

2. Next we'll add a waypoint to the path. The first waypoint will be the starting position of the path. You'll likely have several paths starting from the same place, so it can be beneficial to create a Waypoint you can reuse in multiple paths.

```java
Waypoint startingPoint = new Waypoint(robotLengthInFeet / 2.0, 45.5 / 12.0, 0, 0, 0);
exampleArc.addWaypoint(startingPoint);
```

3. Next we'll add a waypoint that is 3 feet forward of where our robot is. We'll also set it to have a maximum velocity of 5 FPS and arrive at the point with a velocity of 2 FPS.

```java
exampleArc.addWaypointRelative(3, 0, 0, 2, 5);
```

4. We'll add the final waypoint to be an additional 5 feet down the field and 5 feet to the left of our robot. The robot will have a maximum velocity of 2 FPS and arrive at the final point at 0 FPS. It is important that your maximum velocity be greater than or equal to the final velocity of the point before, otherwise the path will not generate correctly. 
```java
exampleArc.addWaypointRelative(5, 5, 0, 0, 2);
```

5. Finally, make sure to add the new path to the return statement at the end of the method. If you forget this step the path will not generate.	 

```java
return asList(exampleArc); // return asList(path1, path2, path3, ...);
```

6. Run the main class and generate your new arcs.

7. To run the path you'll use the FollowArc class that you used for tuning and pass in your new arc.

```java
new FollowArc(new ExampleArc());
```

If you would like your robot to drive the path backwards pass in a `true` as a third parameter into the BobPath constructor.

```java
BobPath backwardsPath = new BobPath(config, "BackwardsPath", true);
```