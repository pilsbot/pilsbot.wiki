```mermaid
graph TD;
  ros_app_bridge -- lighting/indicator/left -->lighting;
  ros_app_bridge -- lighting/indicator/right -->lighting;
  ros_app_bridge -- lighting/brake -->lighting;
  ros_app_bridge -- lighting/headlight -->lighting;
  ros_app_bridge -- lighting/party -->lighting;
```