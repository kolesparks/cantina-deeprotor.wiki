## What is DeepRotor?

**We essentially replaced the car in [AWS DeepRacer](https://aws.amazon.com/deepracer/) with a quadrotor UAV (drone).**

_Didn't click the DeepRacer link? Here's the TL;DR._
> Developers of all skill levels can get hands on with machine learning through a cloud based 3D racing simulator, fully autonomous 1/18th scale race car driven by reinforcement learning, and global racing league.
### Example Training Process
1. The drone's onboard camera sends an image to the model (an observation).
2. The model is a [deep neural network](https://en.wikipedia.org/wiki/Deep_learning) which maps the image to an output action.
3. The action is sent to the drone's control system.
4. The distance between the drone and a target position is measured.
5. A penalty/reward is computed using the output of step 4. 
6. Step 1-5 are repeated _n_ times.
7. The observations, actions, and rewards from the previous _n_ episodes are used to adjust the model.
8. Step 1-7 are repeated until the model can adequately move the drone to the target position. 

_You may read further details about Reinforcement Learning on [Wikipedia](https://en.wikipedia.org/wiki/Reinforcement_learning)._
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