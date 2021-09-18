## Real robot

These steps are for the robot on-board computer (raspberry-pi, jetson) 

1. Clone this repository and hoverboard-driver
```bash
cd ~/catkin_ws/src
git clone https://github.com/HTB-HoverTableBot/hover-table-bot.git
git clone -b htb-devel https://github.com/HTB-HoverTableBot/hoverboard-driver.git
```
Be aware that we are using `htb-devel` branch since it includes mechanical configurations for HTB (wheel distance and diameter).

2. Compile packages and source the workspace
```bash
cd ~/catkin_ws
catkin build htb_description
catkin build htb_gazebo
catkin build htb_base
catkin build hoverboard_driver
source devel/setup.bash
```

3. Run the example
```bash
roslaunch htb_base htb_base.launch
```

Now you can start moving the robot running in a new terminal:
```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```