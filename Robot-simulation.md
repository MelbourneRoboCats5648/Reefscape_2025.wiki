# Robot simulation

## Setting up robot simulation
(for details: [WPILib documentation](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/introduction.html))
1. Install toolchain:
* **Windows**: Install [Visual Studio 2022 Community](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false) with the `Desktop development with C++` workload - note that this is ~11GB!
* **Linux**: Install `build-essential` on Ubuntu/Debian (or equivalent package on other Linux distributions)
* **macOS**: Install [Xcode 14 or later](https://apps.apple.com/us/app/xcode/id497799835)
2. Create new project with desktop support enabled, or enable it on existing project with the `WPILib: Change Desktop Support Enabled Setting` command in VSCode
3. Use `WPILib: Simulate Robot Code` command to build and simulate code. `SimGUI` **should** be enabled, while `Use Real DriverStation` is optional (enable if you want to use the FRC Driver Station app to control the simulated RoboRIO)
* Robot code will be run in debugging mode - feel free to add breakpoints and inspect the code as it runs!

## Useful things in SimGUI
* `Hardware` menu: view details on attached hardware, e.g. motors and encoders.
* `NetworkTables -> SmartDashboard` menu: simulated mechanisms (e.g. elevator in `ElevatorSimulation`) will be visualised here.
* `Plot -> New Plot Window`: plot hardware attributes over time.

## Useful resources

### WPILib documentation
* [`frc::sim` namespace API documentation](https://github.wpilib.org/allwpilib/docs/release/cpp/namespacefrc_1_1sim.html)

### WPILib examples
* [ArmSimulation](https://github.com/wpilibsuite/allwpilib/tree/main/wpilibcExamples/src/main/cpp/examples/ArmSimulation)
* [ElevatorSimulation](https://github.com/wpilibsuite/allwpilib/tree/main/wpilibcExamples/src/main/cpp/examples/ElevatorSimulation), [ElevatorExponentialSimulation](https://github.com/wpilibsuite/allwpilib/tree/main/wpilibcExamples/src/main/cpp/examples/ElevatorExponentialSimulation) (exponential PID). 
* [SimpleDifferentialDriveSimulation](https://github.com/wpilibsuite/allwpilib/tree/main/wpilibcExamples/src/main/cpp/examples/SimpleDifferentialDriveSimulation) (for differential drive, not really useful for us)

### Swerve drivetrain simulation
* [https://github.com/CrossTheRoadElec/Phoenix6-Examples/tree/main/cpp/SwerveWithPathPlanner](https://github.com/CrossTheRoadElec/Phoenix6-Examples/tree/main/cpp/SwerveWithPathPlanner) - also includes drivetrain implementation, handled by Phoenix 6 library
* [https://github.com/4201VitruvianBots/2023SwerveSim](https://github.com/4201VitruvianBots/2023SwerveSim) - Java code!!!