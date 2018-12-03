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
    compile 'com.github.Team319:BobTrajectory:1.0.0'
```

# Build project
Run the WpiLib : Build Robot Code command in VS Code. This will download the dependencies you just added to your project. These dependencies include the support for generating your paths and also the classes needed to run those paths.

4. Create AbstractBobPathCreator class
5. Generate paths
6. Add FollowsArc to drivetrain subsystem
7. Create FollowArc command and pass distance tuning arc run it and tune it
8. Create FollowArc command and pass turning tuning arc run it and tune it
9. Create team paths
10. Profit


## Setup
1. Add the following to your `build.gradle`, This allows you to pull the dependencies needed from a github repository:

```
   repositories {
      jcenter()
      maven { url "https://jitpack.io" }
   }
```
2. Add this line to the dependencies block: 
```
    compile 'com.github.Team319:BobTrajectory:1.0.0'
```

3. Create a class that extends `AbstractBobPathCreator`.
4. Update `getTeamArcs()` with any paths you need. Make sure to add the paths to the list that gets returned. If you do not add them to this list they will not be generated.
5. Add a main method to your class that looks like this:
``` java
    public static void main(String[] args) {
        new YourClassName().generatePaths();
    }
```

6. Run your class, your paths will generate and be placed in your robot code in the frc.arcs package. A GUI window will
also appear with your paths displayed in a list of tabs.
