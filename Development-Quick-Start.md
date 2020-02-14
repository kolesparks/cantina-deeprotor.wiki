### Install Three Things
1. [Vagrant](https://www.vagrantup.com/docs/installation/)
2. [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
3. [VNC Connect](https://www.realvnc.com/en/connect/download/viewer/)

### Then, Run These Commands From Your Host Machine
1. `git clone https://github.com/kolefn/cantina-deeprotor.git`
2. `cd cantina-deeprotor`
3. `./scripts/deeprotor setup`

### Wait 10-15 Minutes
> The script is adding a `deeprotor` command to your host and guest profiles, booting up the guest VM, and installing dependencies needed to build and run the application.

### Connect to the VM Using SSH
>_Run `deeprotor up` first if the VM is not running._
* Run `deeprotor ssh` to connect (Open a new terminal window if you get a "command not found" error).

### Build the Application
* Run `deeprotor build-local` inside the ssh session.

### Setup GUI
> `deeprotor` also installs a desktop environment. This is required for training, evaluation, and inspecting the simulation through the Gazebo UI. 

1. (optional) run `deeprotor run-gui` _The desktop is started automatically when needed but can also be run manually._
2. Access the GUI over VNC Connect at `localhost:5900`

### [Setup AWS](https://github.com/Kolefn/cantina-deeprotor/wiki/AWS-Setup)

### Run the Application

> The simulation is configured using environment variables in `.env` and `.creds`, which should be created by `deeprotor setup` and `deeprotor refresh-creds`.

Once the environment variables are set and adjusted for your use, you can run local training from a GUI terminal.

```bash
deeprotor train-local [--verbose]
```

### Measuring Progress

As the reinforcement learning model improves, the reward function will increase. You can see the graph of this reward function using [AWS Cloudwatch](https://console.aws.amazon.com/cloudwatch/home)

`Metrics` (left panel) -> `All` -> `AWSRoboMakerSimulation` -> `Metrics with no dimensions` -> `Metric Name` -> `DeepRotorRewardPerEpisode`

You can think of this metric as an indicator of how well your model has been trained. If the graph has plateaued, then the model is not learning any further.

![deeprotor-metrics.png](https://github.com/Kolefn/cantina-deeprotor/blob/deeprotor/docs/images/deeprotor-metrics.png)

### Evaluating the model

> This will run the application for a few episodes without updating the model. It is useful for observing behavior at a certain checkpoint. 

```bash
deeprotor evaluate [--verbose]
```

