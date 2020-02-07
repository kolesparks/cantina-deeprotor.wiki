## What is DeepRotor?

**We essentially replaced the car in [AWS DeepRacer](https://aws.amazon.com/deepracer/) with a quadrotor UAV (drone).**

_Didn't click the DeepRacer link? Here's the TL;DR._
> Developers of all skill levels can get hands on with machine learning through a cloud based 3D racing simulator, fully autonomous 1/18th scale race car driven by reinforcement learning, and global racing league.
### Reinforcement Learning
1. A robot sees a cookie.
2. The robot moves.
3. The distance between the robot and the cookie is measured.
4. A penalty/reward is computed using the output of step 3. 
5. The robot's model is updated using the output of step 4. 
6. The algorithm begins again at step 1. 

_You may read further details on [Wikipedia](https://en.wikipedia.org/wiki/Reinforcement_learning)._
## Application Overview
#### The Primary Stack:
* [Tensorflow](https://www.tensorflow.org/) 
* [Gym Reinforcement Learning Toolkit](https://gym.openai.com/)
* [Robot Operating System](https://www.ros.org/)
* [Gazebo Simulator](http://gazebosim.org/)
* [Rotors Simulator](https://github.com/ethz-asl/rotors_simulator)

#### The Role of Each Part
  * **_Tensorflow_** handles the low-level specifics of constructing and training a deep-learning neural network (i.e. the model, the drone's brain).
  * **_Gym_** offers APIs that make Reinforcement Learning research easier. 
  * **_Robot Operating System_** is a communication interface between the model (the brain) and the simulation or real-world drone. 
  * **_Gazebo Simulator_** builds a fake world we can manipulate (e.g. spawn objects, create wind gusts, speed up time, lower gravity). 
  * **_Rotors Simulator_** provides 3D models and tools for drone-focused Gazebo simulations. 