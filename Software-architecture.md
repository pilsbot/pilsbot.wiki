```mermaid
graph TD;
  ros_app_bridge -- lighting/indicator/left -->lightning;
  ros_app_bridge -- lighting/indicator/right -->lightning;
  ros_app_bridge -- lighting/brake -->lightning;
  ros_app_bridge -- lighting/headlight -->lightning;
  ros_app_bridge -- lighting/party -->lightning;
```