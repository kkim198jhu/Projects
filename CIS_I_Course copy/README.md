# Computer-Integrated Surgery

How can a robot follow a user's hand while keeping a surgical tool clear of nearby anatomy? In this Johns Hopkins course, I worked through four simulations covering tool tracking, robot calibration, surface registration, and force-guided motion.

## Projects

| Assignment | What I implemented |
| --- | --- |
| [1. Pointer calibration](./assignments/assignment1/README.md) | Estimated the tip position relative to a tracked marker body and measured the error at test poses. |
| [2. Cartesian robot calibration](./assignments/assignment2/README.md) | Fit a kinematic model to tracker measurements and evaluated forward and inverse kinematics. |
| [3. Surface registration](./assignments/assignment3/README.md) | Used iterative closest point (ICP) registration to align tracked pointer samples with a [femur mesh](./ProximalFemurMeshFile.sur) and estimated target registration error. |
| [4. Robot virtual fixtures](./assignments/assignment4/README.md) | Implemented a two-phase controller that positions a tool at a tube entrance and then responds to simulated hand forces while limiting motion near anatomy. |

## Robot virtual fixtures

[Simulation notebook](./assignments/assignment4/notebooks/assignment4_template.ipynb) · [Controller code](./assignments/assignment4/src/student/) · [Trajectory data](./assignments/assignment4/notebooks/results/trajectory.csv)

The robot first moves the tool tip in a straight line to the tube entrance, coordinating translation and rotation so they finish together. Once the tool reaches the entrance, the user guides it by applying force to the simulated handle.

I used admittance control to turn that force into a desired tip motion. At each time step, the controller solves a constrained least-squares problem to follow the user's input as closely as the joint limits and virtual fixtures allow. The fixtures use signed distances to nearby surfaces to limit how quickly the tool can approach them.

### Simulation results

In the notebook's main run, the tool stopped **within 0.2 mm of the end stop**. The shaft stayed inside the tube, the tip never penetrated a modeled structure, and the robot respected its joint velocity and acceleration limits.

The controller also passed four additional tests with different hand motions or starting conditions.

| Test | Result | Simulated time |
| --- | --- | ---: |
| No wobble | Pass | 78.6 s |
| 0.6 rad tilt | Pass | 57.7 s |
| Fast wobble | Pass | 84.2 s |
| Push toward positive x | Pass | 56.3 s |

## Running Assignment 4

Keep the full CIS directory together. The simulation imports the [robot model from Assignment 2](./assignments/assignment2/src/robot.py) and [shared data types](./data_types). Follow the [setup instructions](./assignments/assignment4/README.md#setup) with Python 3.9 or newer, then run the notebook cells in order.
