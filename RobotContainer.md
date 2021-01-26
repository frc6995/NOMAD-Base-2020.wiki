# RobotContainer Organization
```  public RobotContainer() {
    createConstantsFiles();
    createSubsystems();
    createControllerProfiles();
    createControllers();
    createCommands();
    configureButtonBindings();
    configureDefaultCommands();
  }
```
The `RobotContainer` class has a constructor made up of several smaller methods. Each one creates or configures a different part of the code.