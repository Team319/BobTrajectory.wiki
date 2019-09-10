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
    compile 'com.github.Team319:BobTrajectory:master-SNAPSHOT'
```

# Build project
Run the WpiLib : Build Robot Code command in VS Code. This will download the dependencies you just added to your project. These dependencies include the support for generating your paths and also the classes needed to run those paths.

# Running the application
Create a class similar to below and run the main method.

```java
public class BobTrajectory {
    public static void main(String... args) {
        new PlotterFrame();
    }
}
```

# Creating your own paths
When you first start up the application you will see a window like this:

![](https://i.imgur.com/DVJ1i5M.png)

* Clicking the + will give you a popup to name a new path.
* Clicking the - will delete the currently selected path.
* Clicking the C will bring up the robot configuration page.

## Robot Configuration Page
![](https://i.imgur.com/TjcRY3z.png)

* Robot Length(f) - The length of the robot in feet, this will only be used to draw the perimeter of the robot in the GUI.
* Robot Width(f) - The width of the robot in feet, this will only be used to draw the perimeter of the robot in the GUI.
* Wheel Base(f) - The distance between the wheels on each side of the drive train. This will be used to generate the two side paths at the correct distances.
* Maximum Acceleration(f/s2) - The maximum acceleration you want your robot to accelerate through the paths at. This will be used globally across all paths.
* Maximum Velocity(f/s) - The maximum velocity you want your robot to run through the paths at. This will be used globally across all paths as the default but will be changeable for each segment of each path.