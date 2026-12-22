# Florian Pfleiderer

I’m a robotics software engineer at **Agile Robots SE** in Munich, Germany. I build learning-based control systems for real robots.

[Website](https://www.florianpfleiderer.at/) · [Papers and theses](https://www.florianpfleiderer.at/writing) · [LinkedIn](https://www.linkedin.com/in/fpfleiderer/) · [Email](mailto:florian@pfleiderer.at)

## Selected projects

- **[rostop](https://github.com/florianpfleiderer/rostop)** is a Rust terminal monitor for ROS 2. Inspect topic rates, bandwidth, jitter and message fields over SSH. Try `rostop --demo` to explore simulated traffic.
- **[TSSAgent](https://github.com/florianpfleiderer/TSSAgent)** compares Transformer and recurrent world models for cloth flattening. I used model predictive control to plan where to pick and place the fabric.
- **[robot_control_sim](https://github.com/florianpfleiderer/robot_control_sim)** is a 2D simulator in C++17 and ROS 2. Switch between PID and model predictive controllers to see how they handle disturbances with Kalman state estimation.

I also contributed Docker support to [Point-SLAM](https://github.com/eriksandstroem/Point-SLAM/pull/34) and [SceneRF](https://github.com/astra-vision/SceneRF/pull/32).

## Research

**MSc in Computer Science · University of St Andrews, 2025**

I compared Transformer and recurrent world models for cloth flattening on recorded simulation trajectories. My best Transformer variant achieved 0.596 mean normalised cloth coverage versus 0.445 for PlaNet-ClothPick. Planning took longer and mean reward was lower.

**BSc in Electrical Engineering and Information Technology · TU Wien, 2024**

I [evaluated CYWS-3D](https://github.com/florianpfleiderer/CYWS3D-pipeline) on five indoor scenes from ObChange. It detected some objects that 3D reconstruction missed near surface edges, but struggled with small objects. Overall F1 was 0.35 versus 0.72 for the baseline at an IoU threshold of 0.5.

## TU Wien Racing

From March 2022 to October 2023, I worked on lap-time simulation and led software development for the race car’s STM32-based electronic control unit. In March 2023, TU Wien Racing [ranked 22nd of 279 teams worldwide](https://www.tuwienracing.at/post/edge-unboxed-der-weg-nach-ganz-oben) in Formula Student Electric.
