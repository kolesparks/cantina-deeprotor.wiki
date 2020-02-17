Relative to upstream, this repo changes what we train and how we train it. In order to validate the how, we can train the original Deepracer model using our local infrastructure. 

To train on the Deepracer model:

1. `git checkout racer-on-rotor`
2. `git submodule update --init`
3. If you haven't yet run `deeprotor setup`, run that now. Otherwise, log into the VM with `deeprotor ssh` then run `source scripts/setup_dependencies.sh`

Then just follow the [quickstart instructions](https://github.com/Kolefn/cantina-deeprotor/wiki/Development-Quick-Start#connect-to-the-vm-using-ssh) to build and run the sim.