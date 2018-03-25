The SmartDashboard starts initially with no idea of how to layout the components that have been placed by the robot code. That layout can be edited by selecting View->Editable and dragging each element into place. Once you are satisfied with the layout, you can do File->Save and the layout should be saved in a file named something like

    c:\Users\_User_\SmartDashboard\save.xml

In our robot code, we have some choosers initialized in AutonomousInit which is not necessarily run when the Driver Station starts. This has been pretty frustrating. The best advice I have on how to recover the SmartDashboard once the configuration is lost is:

    start the Driver Station and select Autonomous
    close the Driver Station and close the SmartDashboard
    zero out the save.xml file
    start the Driver Station again; it should still have Autonomous mode selected
    check the SmartDashboard - do you see the elements you want?
    Select View->Editable
    drag all the elements into the layout you prefer
    Select File->Save
    Close Driver Station and Smart Dashboard and restart Driver Station to check your work.

Next time, the choosers should be in RobotInit, I think.
 