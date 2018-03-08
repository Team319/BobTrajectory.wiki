Tuning trajectories requires tuning of the PID constants for the motion profile, but also tuning the configuration of your trajectory.  Tuning the configuration ensures that there is a one-to-one relationship between the units in your trajectory, and what the bot does on the field.  Tuning the PID constants ensures that the bot can accurately follow the trajectories you define.

# Tuning Process
## Motion Profile Constants
1. Put the bot on blocks so the wheels are not touching the ground.
2. Follow CTRE's velocity tuning algorithm in the [SRX Software Reference Manual](https://github.com/CrossTheRoadElec/Phoenix-Documentation/raw/master/Talon%20SRX%20Victor%20SPX%20-%20Software%20Reference%20Manual.pdf).
3. This will get you close enough to follow the trajectories below.
4. If you have enough space, you can perform the CTRE velocity tuning algorithm with the bot on the ground for a closer F and P.

## Distance
1.  Configure the BobTrajectory with your best guesses for wheelbase and scale factor.
2.  Generate a trajectory that drives the robot 5 feet straight forward and save it to the RoboRio.
3.  Mark where the robot starts, have the robot follow the trajectory, and mark where the robot ends.
4.  If the robot did not end 5 feet from its origin point, adjust the scale factor accordingly, regenerate the trajectory, and upload to the rio again.  Repeat the process until the robot drives 5 feet 3 times in a row.

## Angle
1.  Configure the BobTrajectory with your best guesses for wheelbase and use the scale factor determined in the above steps.
2.  Generate a trajectory that drives the robot 5 feet in X, 4 feet in Y, and ends 89.99 degrees (the math in the code can't handle 90 degrees yet) from where it started. Save it to the RoboRio.
3.  Mark where the robot starts, have the robot follow the trajectory, and mark where the robot ends.
4.  If the robot did not turn 90 degrees, adjust your wheelbase accordingly, regenerate the trajectory, and upload to the rio again.  Repeat the process until the robot turns 90 degrees 3 times in a row.

## Fine Tuning Motion Profile Constants
1.  Configure the BobTrajectory with your wheelbase and scale factor determined in the above steps.
2.  Generate a trajectory that drives the robot 5 feet straight forward and save it to the RoboRio.
3.  Publish the velocity of the left and right sides of the drivetrain to smartdashboard
4.  Have the robot follow the trajectory, note the response in the plots on smart dashboard / shuffleboard.
5.  Keep F from the CTRE tutorials above, increase P until the bot overshoots its target velocity a little, then increase D to smooth it back out.  Aim for as close to a trapezoidal velocity profile as possible.
