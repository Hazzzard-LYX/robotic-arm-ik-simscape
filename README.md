# Four-DOF Robotic Arm Linear Motion Simulation with Simscape

This repository contains a MATLAB Simulink / Simscape Multibody simulation project for a four-degree-of-freedom robotic arm. The mechanical structure was first modeled in SolidWorks, exported as STEP files, and then reconstructed in Simscape Multibody for motion simulation.

The main goal of this project is to simulate and verify the linear motion of the end-effector of a four-DOF robotic arm.

## Overview

This project focuses on the modeling and simulation workflow of a robotic arm system. A simplified robotic arm model was built in SolidWorks, and the corresponding STEP files were imported into MATLAB Simulink through Simscape Multibody.

Based on the kinematic relationship of the robotic arm, the motion of each joint is controlled to make the end-effector perform approximately linear motion. The simulation result is used to verify the feasibility of the kinematic model and the Simscape-based robotic arm structure.

## Features

- Four-degree-of-freedom robotic arm model
- Simple mechanical modeling in SolidWorks
- STEP-based CAD geometry import
- Simscape Multibody model construction
- MATLAB / Simulink motion simulation
- End-effector linear motion verification
- Simulation demonstration videos


## Modeling Workflow

The project was developed through the following workflow:

1. Build a simplified four-DOF robotic arm structure in SolidWorks.
2. Export each mechanical part or assembly as STEP files.
3. Import the STEP geometry into Simscape Multibody.
4. Define the joint structure and motion constraints in Simulink.
5. Derive the required joint motion based on the desired end-effector linear trajectory.
6. Run the simulation and observe the motion of the robotic arm.
7. Compare the simulated end-effector motion with the expected linear motion.

## Requirements

The project requires the following software and toolboxes:

- MATLAB
- Simulink
- Simscape
- Simscape Multibody

SolidWorks is only required if you want to modify the original CAD model or re-export the STEP files.

Tested environment:

```text
MATLAB: R20XXx
Simulink: R20XXx
Simscape: R20XXx
Simscape Multibody: R20XXx
```

Please replace the version information above according to your own MATLAB environment.

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/Hazzard-LYX/robotic-arm-ik-simscape.git
cd robotic-arm-ik-simscape
```

2. Open MATLAB.

3. Add the repository folder to the MATLAB path.

4. Open the Simulink model:

```matlab
open_system("models/robotic_arm_simscape.slx")
```

5. Run the simulation in Simulink.

6. Observe the motion of the robotic arm and check whether the end-effector follows the expected linear trajectory.

## Demo

Simulation videos are provided in the `media/` folder.

- `simulation_demo_10s.mp4`: short demonstration of the robotic arm simulation
- `model_details.mp4`: detailed view of the Simscape model and simulation setup

## Documentation

The `docs/` folder contains supporting documents for the project:

- `docs/kinematic_equations.md`: kinematic analysis and motion equations
- `docs/project_report.pdf`: project report and simulation explanation

## Notes

If the Simscape model cannot locate the imported CAD geometry, check whether the model uses absolute file paths. For better portability, the STEP files should be stored inside the repository and referenced through relative paths.

Generated files, cache files, and temporary MATLAB / Simulink files are excluded from version control through `.gitignore`.

## Future Work

Possible future improvements include:

- Improving the accuracy of end-effector linear motion
- Adding trajectory error analysis
- Adding more motion cases for validation
- Improving the CAD model and joint constraints
- Exporting simulation animations for clearer visualization
- Extending the model to more complex robotic arm structures

## License

This project is released under the MIT License.
