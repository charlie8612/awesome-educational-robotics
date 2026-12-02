# Awesome Educational Robotics

> A curated list of open, practical, and classroom-ready resources for teaching and learning robotics.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Links](https://github.com/charlie8612/awesome-educational-robotics/actions/workflows/links.yml/badge.svg)](https://github.com/charlie8612/awesome-educational-robotics/actions/workflows/links.yml)
[![CC0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)

[繁體中文](README.zh-TW.md)

This list favors resources that are open source, affordable, reproducible, and supported by real learning materials. It covers the path from first classroom robots to ROS 2 and embodied AI.

## Contents

- [How to use this list](#how-to-use-this-list)
- [Learning paths](#learning-paths)
- [Educational robot platforms](#educational-robot-platforms)
- [Courses and curricula](#courses-and-curricula)
- [Simulators and virtual labs](#simulators-and-virtual-labs)
- [Programming environments](#programming-environments)
- [Robot learning and embodied AI](#robot-learning-and-embodied-ai)
- [Competitions and project-based learning](#competitions-and-project-based-learning)
- [Books and open references](#books-and-open-references)
- [Teacher resources](#teacher-resources)
- [Related awesome lists](#related-awesome-lists)
- [Contributing](#contributing)

## How to use this list

Markers describe what you can expect:

- 🟢 Free and open source
- 🧰 Hardware build files or bill of materials available
- 🎓 Structured lessons, labs, or assignments
- 🧪 Works without physical hardware
- 🧱 Block-based programming available
- 🤖 ROS or ROS 2 support
- 🧠 Robot learning or embodied AI
- 🌏 Non-English or multilingual material

Start by choosing the learner, then the least expensive platform that meets the learning objective. A simulator is usually enough for algorithms; physical hardware becomes valuable when sensing, calibration, electronics, and debugging are part of the lesson.

## Learning paths

### First steps — ages 8+

1. Use [Scratch](https://scratch.mit.edu/) or [MakeCode](https://www.microsoft.com/makecode) to learn events, loops, and sensor feedback.
2. Build line following and obstacle avoidance with micro:bit, LEGO, VEX, or an Arduino-compatible robot.
3. Introduce state machines and simple proportional control.

### Maker to undergraduate

1. Learn Python and basic electronics with a small differential-drive robot.
2. Use [Webots](https://cyberbotics.com/) or [Gazebo](https://gazebosim.org/) for localization, control, and planning.
3. Move to [ROS 2](https://docs.ros.org/) with TurtleBot, Duckiebot, or a compatible open platform.
4. Study kinematics, estimation, SLAM, and feedback control through reproducible labs.

### Robot learning and embodied AI

1. Learn manipulation in simulation with MuJoCo, Isaac Lab, or ManiSkill.
2. Collect demonstrations and train a policy with LeRobot.
3. Evaluate in simulation before moving to a low-cost arm such as SO-100/SO-101.
4. Document datasets, hardware revisions, safety limits, and real-world failure cases.

## Educational robot platforms

### Early learning and classroom kits

- [micro:bit](https://microbit.org/) — Accessible physical computing board with classroom lessons and block/Python programming. 🧱 🎓
- [LEGO Education SPIKE](https://education.lego.com/en-us/products/lego-education-spike-prime-set/45678/) — Construction-based robotics with Scratch-style blocks and Python. 🧱 🎓
- [VEXcode VR](https://vr.vex.com/) — Browser-based virtual robot for learning programming without hardware. 🧪 🧱 🎓
- [Thymio](https://www.thymio.org/) — Open educational mobile robot with visual and text programming paths. 🟢 🧱 🎓
- [e-puck](https://www.gctronic.com/doc/index.php/e-puck2) — Compact research and teaching robot with mature simulation support. 🤖

### Open and maker-friendly robots

- [Otto DIY](https://github.com/OttoDIY) — Open, 3D-printable walking robot with an education ecosystem. 🟢 🧰 🧱
- [OpenBot](https://github.com/isl-org/OpenBot) — Turns a smartphone into the sensing and compute system for a small mobile robot. 🟢 🧰
- [JPL Open Source Rover](https://github.com/nasa-jpl/open-source-rover) — Buildable rover inspired by NASA's Mars rovers. 🟢 🧰
- [Mini Pupper](https://github.com/mangdangroboticsclub/mini_pupper) — Open-source quadruped for locomotion, ROS, and maker education. 🟢 🧰 🤖
- [Freenove Robot Dog](https://github.com/Freenove/Freenove_Robot_Dog_Kit_for_Raspberry_Pi) — Raspberry Pi quadruped with build instructions and Python examples. 🟢 🧰

### ROS and autonomy platforms

- [TurtleBot3](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/) — Modular ROS 2 mobile robot widely used for navigation education. 🟢 🧰 🤖 🎓
- [Duckietown](https://www.duckietown.com/) — Robotics and AI learning ecosystem built around miniature autonomous vehicles and cities. 🟢 🤖 🎓
- [F1TENTH](https://f1tenth.org/) — Open autonomous racing platform with university courses and competitions. 🟢 🧰 🤖 🎓
- [MuSHR](https://mushr.io/) — Low-cost autonomous vehicle platform for education and research. 🟢 🧰 🤖 🎓
- [Linorobot2](https://github.com/linorobot/linorobot2) — ROS 2 software stack for building custom mobile robots. 🟢 🧰 🤖
- [Andino](https://github.com/Ekumen-OS/andino) — Fully open-source differential-drive robot designed for education. 🟢 🧰 🤖

### Manipulation and robot learning

- [LeRobot SO-100/SO-101](https://github.com/TheRobotStudio/SO-ARM100) — Low-cost, open robot arm family used with Hugging Face LeRobot. 🟢 🧰 🧠
- [OpenMANIPULATOR-X](https://emanual.robotis.com/docs/en/platform/openmanipulator_x/overview/) — Open ROS-compatible educational manipulator. 🟢 🧰 🤖
- [Franka Research 3](https://franka.de/franka-research-3) — Research manipulator with a strong teaching and research software ecosystem. 🤖 🧠

## Courses and curricula

- [Modern Robotics](https://modernrobotics.northwestern.edu/) — Free textbook, videos, software, and assignments on mechanics, planning, and control. 🟢 🎓
- [MIT Underactuated Robotics](https://underactuated.csail.mit.edu/) — Interactive notes and course materials on dynamics and control. 🟢 🧪 🎓
- [MIT Robotic Manipulation](https://manipulation.csail.mit.edu/) — Perception, planning, and control for manipulation using Drake. 🟢 🧪 🎓
- [ETH Zürich Programming for Robotics – ROS](https://rsl.ethz.ch/education-students/lectures/ros.html) — ROS-focused university course with practical exercises. 🤖 🎓
- [F1TENTH Course](https://f1tenth.org/learn.html) — Lectures, labs, and projects for autonomous racing. 🟢 🤖 🎓
- [Duckietown Learning Experiences](https://docs.duckietown.com/) — Structured autonomy lessons spanning perception, control, and planning. 🟢 🤖 🎓
- [Robotics Academy](https://robotacademy.net.au/) — Free short lessons by Peter Corke covering core robotics topics. 🟢 🎓
- [ROS 2 Tutorials](https://docs.ros.org/en/rolling/Tutorials.html) — Official progressive tutorials for ROS 2 concepts and tools. 🟢 🤖
- [Robotics Simulation Labs](https://github.com/felipenmartins/Robotics-Simulation-Labs) — Sequential Webots/Python labs from line following through path planning. 🟢 🧪 🎓

## Simulators and virtual labs

- [Webots](https://cyberbotics.com/) — Open-source simulator with many ready-to-use educational robot models. 🟢 🧪 🤖
- [Gazebo](https://gazebosim.org/) — Open robotics simulator closely integrated with ROS 2. 🟢 🧪 🤖
- [MuJoCo](https://mujoco.org/) — Open-source physics engine widely used in control and robot learning. 🟢 🧪 🧠
- [PyBullet](https://pybullet.org/) — Python-friendly physics simulation for robotics and reinforcement learning. 🟢 🧪 🧠
- [Drake](https://drake.mit.edu/) — Model-based design and verification toolbox for robotics. 🟢 🧪
- [NVIDIA Isaac Lab](https://isaac-sim.github.io/IsaacLab/) — GPU-accelerated framework for robot learning workflows. 🟢 🧪 🧠
- [ManiSkill](https://www.maniskill.ai/) — Simulation and benchmark framework for generalizable manipulation. 🟢 🧪 🧠
- [VEXcode VR](https://vr.vex.com/) — Zero-install virtual robotics environment for beginners. 🧪 🧱

## Programming environments

- [Scratch](https://scratch.mit.edu/) — Block-based creative coding used by many introductory robot platforms. 🟢 🧱
- [Microsoft MakeCode](https://www.microsoft.com/makecode) — Blocks and JavaScript/Python environments for physical computing. 🟢 🧱
- [Blockly](https://developers.google.com/blockly) — Library for building block-based programming interfaces. 🟢 🧱
- [Arduino](https://www.arduino.cc/education) — Open hardware/software ecosystem with classroom material. 🟢 🎓
- [MicroPython](https://micropython.org/) — Python implementation for microcontrollers, suitable for a gentle transition to text coding. 🟢
- [ROS 2](https://docs.ros.org/) — Middleware, tools, libraries, and conventions for building robot systems. 🟢 🤖
- [Hugging Face LeRobot](https://github.com/huggingface/lerobot) — Models, datasets, and tools for real-world robot learning. 🟢 🧠

## Robot learning and embodied AI

- [LeRobot](https://github.com/huggingface/lerobot) — End-to-end open tooling for collecting data, training policies, and deploying on robots. 🟢 🧠
- [Open X-Embodiment](https://robotics-transformer-x.github.io/) — Large multi-robot dataset and research collaboration for generalist robot learning. 🟢 🧠
- [LIBERO](https://libero-project.github.io/) — Benchmark for lifelong robot learning with task suites and datasets. 🟢 🧪 🧠
- [RoboMimic](https://robomimic.github.io/) — Framework and datasets for learning robot policies from demonstrations. 🟢 🧪 🧠
- [Gymnasium Robotics](https://robotics.farama.org/) — Standard reinforcement-learning environments for robotics. 🟢 🧪 🧠
- [Stanford CS224R](https://cs224r.stanford.edu/) — Deep reinforcement learning course with a robotics focus. 🎓 🧠

## Competitions and project-based learning

- [FIRST LEGO League](https://www.firstlegoleague.org/) — Team-based STEM program combining robot challenges and innovation projects.
- [RoboCupJunior](https://junior.robocup.org/) — International educational robotics initiative with soccer, rescue, and on-stage leagues.
- [World Robot Olympiad](https://wro-association.org/) — International robotics competition with multiple age divisions.
- [VEX Robotics Competition](https://www.vexrobotics.com/competition) — Classroom-to-competition ecosystem spanning several age groups.
- [F1TENTH Autonomous Racing](https://f1tenth.org/) — Open autonomous racing competition tied to university-level curriculum. 🟢 🤖
- [NASA Space Robotics Challenge](https://www.nasa.gov/directorates/stmd/prizes-challenges-crowdsourcing-program/space-robotics-challenge/) — Simulation-centered robotics challenges inspired by space exploration. 🧪

## Books and open references

- [Introduction to Autonomous Robots](https://github.com/Introduction-to-Autonomous-Robots/Introduction-to-Autonomous-Robots) — Open textbook covering sensors, motion, estimation, planning, and control. 🟢
- [Modern Robotics: Mechanics, Planning, and Control](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) — Free preprint and companion software. 🟢
- [Planning Algorithms](https://lavalle.pl/planning/) — Free reference covering motion planning, sensing uncertainty, and decision making. 🟢
- [A Gentle Introduction to ROS](https://www.cse.sc.edu/~jokane/agitr/) — Free introductory ROS book. 🟢 🤖
- [Robotics, Vision and Control](https://petercorke.com/books/robotics-vision-control-all-versions/) — Applied robotics reference with MATLAB and Python editions.

## Teacher resources

- [Carnegie Mellon Robotics Academy](https://www.cmu.edu/roboticsacademy/) — Research-backed curricula, certifications, and classroom resources. 🎓
- [NASA STEM – Robotics](https://www.nasa.gov/learning-resources/for-educators/) — Space-themed activities and educator resources. 🎓
- [micro:bit Classroom](https://classroom.microbit.org/) — Tools for running coding lessons and sharing student programs. 🧱 🎓
- [ROS Education](https://ros.org/blog/education/) — Educational resources from the ROS community. 🤖 🎓
- [Arm Introduction to Robotic Systems Education Kit](https://github.com/arm-university/Introduction-to-Robotic-Systems-Education-Kit) — Lecture slides and hands-on labs for an undergraduate robotics course. 🟢 🎓

## Chinese-language resources

- [古月居 ROS 入门 21 讲](https://www.guyuehome.com/) — Chinese ROS learning material and developer community. 🌏 🤖
- [鱼香 ROS](https://fishros.com/) — Chinese ROS/ROS 2 tutorials, tools, and community resources. 🌏 🤖
- [Awesome ROS](https://github.com/ps-micro/awesome-ros) — Curated Chinese and English ROS and robotics resources. 🟢 🌏 🤖
- [Awesome Embodied AI CN](https://github.com/a-bo/awesome-embodied-ai-cn) — Chinese guide to embodied AI papers, courses, projects, datasets, and simulators. 🟢 🌏 🧠

- [Botstest](https://botstest.com/) — Browse Chinese and English robotics learning roadmaps alongside robot model profiles, development tools, and datasets.

## Related awesome lists

- [Awesome Robotics](https://github.com/kiloreux/awesome-robotics)
- [Robotics Coursework](https://github.com/mithi/robotics-coursework)
- [Awesome Robotics Teaching](https://github.com/mathworks-robotics/awesome-robotics-teaching)
- [Awesome Robotic Platforms](https://github.com/ChuangYan2/awesome-robotic-platforms)
- [Awesome Robotics Libraries](https://github.com/jslee02/awesome-robotics-libraries)
- [Awesome ROS 2](https://github.com/fkromer/awesome-ros2)

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

This is a curated list, not a directory. A strong addition should have a clear educational use, stable documentation, and enough information for another person to reproduce the experience.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this work under [CC0 1.0](LICENSE).
