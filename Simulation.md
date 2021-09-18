## Simulation

1. Clone this repository
```bash
cd ~/catkin_ws/src
git clone https://github.com/HTB-HoverTableBot/hover-table-bot.git
```
2. Compile packages and source the workspace
```bash
cd ~/catkin_ws
catkin build htb_description
catkin build htb_gazebo
source devel/setup.bash
```

3. Run the example
```bash
roslaunch htb_gazebo htb_empty_world.launch
```

Now you can start moving the robot running in a new terminal:
```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```