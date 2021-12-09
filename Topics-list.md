# List of all topics on the pilsbot

| ros topic                             |   topic type       | topic meaning                                  |
| ------------------------------------- | ------------------ | ---------------------------------------------- | 
| /lighting/indicator/left              | std_msgs::Bool     | Left light indicator is on                     |
| /lighting/indicator/right             | std_msgs::Bool     | Right light indicator is on                    |
|                                       | std_msgs::Bool     | Party lighting is on                           |
| /lighting/brake                       | std_msgs::Bool     | Brake light indicator is on                    |
| /lighting/headlight                   | std_msgs::Bool     | Headlight are on                               |
|                                       | std_msgs::Float32  | Percentage of the battery                      |
|                                       | std_msgs::Float32  | Current velocity of the Pilsbot                |
|                                       | std_msgs::Float32  | Actual sound value of the Pilsbot audio        |
| /pilsbot_velocity_controller/cmd_vel  | AckermannMsgs::AckermannDriveStamped | Speed and steering angle control (steering_angle_velocity determines the amount of the active steering component) |
| /head_mcu/steering_angle_raw          | std_msgs::Float32  | Raw value of ADC measured steering angle       |
| /head_mcu/endstop_l                   | std_msgs::Bool     | True if endstop left is triggered              |
| /head_mcu/endstop_r                   | std_msgs::Bool     | True if endstop right is triggered             |
| /steering_angle_normalized            | std_msgs::Float32  | Normalized steering angle (Rad)                |
| /app/driver                           | std_msgs::String   | Name of the current pilsbot-driver             |
| /app/cmd/sound_value                  | std_msgs::Float32  | User sound value to set for the audio          |
|                                       | std_msgs::Float32  | Actual audio sound value                       |
| /app/cmd/joystick                     | sensor_msgs::Joy   | Values of the left and right joystick axis     |
| /app/cmd/emergency/stop               | std_msgs::Bool     | True if user wants to manualy turn off system  |
| /app/cmd/lighting/indicator/left      | std_msgs::Bool     | User set lighting indicator left               |
| /app/cmd/lighting/indicator/right     | std_msgs::Bool     | User set lighting indicator right              |
| /app/cmd/lighting/indicator/party     | std_msgs::Bool     | User set party lighting on/off                 |
| /app/cmd/lighting/indicator/headlight | std_msgs::Bool     | User set headlights on/off                     |
| /app/cmd/control/mode                 | std_msgs::String   | {'two_joysticks', 'one_joystick', 'automatic'} |
|                                       | std_msgs::String   | Actual control mode of the Pilsbot {'two_joysticks', 'one_joystick', 'automatic'} |
|                                       | sensor_msgs::Image | Camera stream (if possible with AprilTags detection) |