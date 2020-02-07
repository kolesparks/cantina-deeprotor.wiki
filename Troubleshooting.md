### Troubleshooting

#### Where do I find logs?
Colcon build logs are located in `simulation_ws/log`. Simulation and training logs are located in `~/.ros/log/latest`.

#### The robot does not look like it is training.

The training algorithm has two phases. The first is when the reinforcement learning model is used to make the drone move in the world, 
while the second is when the algorithm uses the information gathered in the first phase to improve the model. In the second
phase, no new commands are sent to the drone, meaning it will appear as if it is stopped, spinning in circles, or drifting off
aimlessly.

#### Local training stalls.
See this issue [Local training stalls after several hours](https://github.com/Kolefn/cantina-deeprotor/issues/8)

#### Need help?

Search issues or file a new one [here](https://github.com/Kolefn/cantina-deeprotor/issues)