Windows (following [this](http://wiki.ros.org/Installation/Windows) or [this](https://index.ros.org/doc/ros2/Installation/Foxy/Windows-Install-Binary/) Tutorial):
1. Download https://docs.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=msvc-160&viewFallbackFrom=vs-2019
2. Choose "Desktop Development with C++"
3. Paste this shady code into a CMD with administrative privileges:
```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
4. [...] do the rest in this tutorial for ROS2 (and change noetic to foxy whereever you find it)

5. `cd somewhere && mkdir -p pilsbot_ws/src`
6. `git clone all_important_repos`
7. `colcon build`
8. `source install/setup.bat`
9. `ros2 launch jetsopn_camera jetson_camera_launch.py`