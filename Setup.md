## Setup
1. Install e(fx)clipse for eclipse: https://www.eclipse.org/efxclipse/install.html#for-the-lazy
2. Install the included json-simple-1.1.1.jar as a third party library: http://wpilib.screenstepslive.com/s/4485/m/13503/l/682619-3rd-party-libraries
3. In Main.java:
    1. Configure your trajectory via the SrxTranslator.Config (wheelbase is in feet and wheel diameter is in inches).
    2. Add a WaypointSequence (positive X is forward, positive Y is left, units are in feet and radians)
5. Run Main.java, you'll see the generated path in a new window.
6. Download your exported trajectory JSON file to the roborio.
    > See this page for more details: 
7. Import via the roborio with SrxTrajectoryImporter.