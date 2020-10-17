# List of all topics on the pilsbot

| ros topic                             |   topic type      | topic meaning                                  |
| ------------------------------------- | ----------------- | ---------------------------------------------- | 
| /lighting/indicator/left              | std_msgs::Bool    | left light indicator is on                     |
| /lighting/indicator/right             | std_msgs::Bool    | right light indicator is on                    |
|                                       | std_msgs::Bool    | Party lighting is on                           |
| /lighting/brake                       | std_msgs::Bool    | brake light indicator is on                    |
| /lighting/headlight                   | std_msgs::Bool    | headlight are on                               |
|                                       | std_msgs::Float32 | Percentage of the battery                      |
|                                       | std_msgs::Float32 | Current velocity of the Pilsbot                |
|                                       | std_msgs::Float32 | actual sound value of the Pilsbot audio        |
| /app/driver                           | std_msgs::String  | Name of the current pilsbot-driver             |
| /app/cmd/sound_value                  | std_msgs::Float32 | user sound value to set for the audio          |
| /app/cmd/joystick/left                | std_msgs::Float32 | values of the left joystick                    |
| /app/cmd/joystick/right               | std_msgs::Float32 | values of the right joystick                   |
| /app/cmd/turn_off                     | std_msgs::Bool    | true if user wants to manualy turn off system  |
| /app/cmd/lighting/indicator/left      | std_msgs::Bool    | user set lighting indicator left           |
| /app/cmd/lighting/indicator/right     | std_msgs::Bool    | user set lighting indicator right          |
| /app/cmd/lighting/indicator/party     | std_msgs::Bool    | user set party lighting on/off              |
| /app/cmd/lighting/indicator/headlight | std_msgs::Bool    | user set headlights on/off              |
| /app/cmd/control_mode                 | std_msgs::String  | {'two_joysticks', 'one_joystick', 'automatic'} |
|                                       | std_msgs::String  | actual controle mode of the pilsbot {'two_joysticks', 'one_joystick', 'automatic'} |
|                                       |                   | camera stream (if possible with apriltag detection) |