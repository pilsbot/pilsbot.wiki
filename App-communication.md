### Prerequisites:
- bootstrap pilsbot workspace as explained [here](https://github.com/pilsbot/workspace)
- install the latest [PilsBot App release](https://github.com/pilsbot/app/releases)

### Start the WebSocket server
- `cd <path_of_your_workspace>/src/ros_bridge_suite/rosbridge_server/scripts`
- `ros2 run rosbridge_server rosbridge_websocket`
- you should see something like : `[INFO] [rosbridge_websocket]: Rosbridge WebSocket server started on port 9090` on your terminal

### Start the PilsBot App
- tap on `Connect`
- at this point, the app is publishing the control values to the topics defined [here](https://github.com/pilsbot/pilsbot/wiki/Topics-list)