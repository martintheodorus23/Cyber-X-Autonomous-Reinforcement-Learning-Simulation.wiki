# Cyber-X: An Autonomous Reinforcement Learning Simulation Platform

## 🔬 Abstract

Cyber-X constitutes a browser-based simulation environment designed to explicate the principles of Q-Learning (Reinforcement Learning) within a continuous two-dimensional plane.

In contradistinction to traditional game artificial intelligence, which typically adheres to pre-determined algorithms such as A* or Finite State Machines, the autonomous agent within this simulation commences operations with a complete absence of prior knowledge. Competence in navigation, obstacle avoidance, and resource acquisition is acquired exclusively through empirical trial and error, whereby behavioral optimization is achieved iteratively via a structured reward and penalty mechanism.

## 🧠 Methodology

Algorithmic Implementation: Q-Learning

The autonomous agent employs a Q-Learning algorithm to maximize the cumulative reward metric.

State Space: The agent perceives its environment through a simplified input matrix consisting of the following parameters:

LIDAR Sensors: Three ray-casting sensors (Port, Center, Starboard) utilized for the detection of proximity to structural impediments.

Target Vector: The relative angular trajectory toward the nearest "Data Packet" (Resource).

Action Space: During each temporal frame, one of three discrete actions is selected for execution:

Forward Thrust Application (Simultaneous activation of both motors)

Port Turn Execution (Activation of the right motor)

Starboard Turn Execution (Activation of the left motor)

### Reward Function:

+100 units granted for successful data acquisition.

+1 unit granted for the reduction of Euclidean distance to the target (Reward Shaping).

-1.5 units deducted for the increase of Euclidean distance from the target.

-100 units deducted for collision with environmental obstacles.

-0.1 units deducted per frame as a penalty for existence (to incentivize velocity).

### Physics Engine Specifications

The simulation executes within a bespoke physics engine implemented in JavaScript, characterized by the following mechanics:

Differential Steering: Locomotion is governed by independent thrust vectors on the port and starboard sides, necessitating the simulation of tank-style controls in lieu of direct velocity manipulation.

Inertia & Friction: The agent possesses defined mass and momentum properties, rendering precise control non-trivial and necessitating the algorithmic acquisition of drift compensation strategies.

### Procedural Animation Techniques

The visual manifestation of the "Plasma Drone" is generated via real-time mathematical computation:

Polar Coordinates: The morphology of the chassis is defined by a polar function r(θ) modulated by sinusoidal waves.

Reactive Deformation: The mesh undergoes deformation contingent upon motor intensity and velocity, imparting an organic, gelatinous aesthetic to the visual representation.

## 🛠️ Technological Stack

Programming Language: Vanilla JavaScript (ECMAScript 6 and subsequent iterations)

Rendering Engine: HTML5 Canvas API

Styling Framework: TailwindCSS (delivered via Content Delivery Network) for the User Interface Overlay

External Dependencies: None; the physics and machine learning logic are authored de novo.

## 🚀 Execution Procedures

Repository Cloning:
The repository must be cloned via the following command:

git clone [https://github.com/martintheodorus23/Cyber-X-Autonomous-Reinforcement-Learning-Simulation.git](https://github.com/martintheodorus23/Cyber-X-Autonomous-Reinforcement-Learning-Simulation.git)



### Initialization:
The index.html file is to be opened within a modern web browser.

### Control Modes:
The "Toggle AI" interface element may be utilized to alternate between Neural Network control and manual keyboard input.

Developed by Martin Theodorus as an experimental inquiry into AI-assisted development and Machine Learning concepts.