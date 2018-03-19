Чтобы полноценно использовать IDE, необходимо:
1. Запускать IDE из консоли, чтобы она получила переменные окружения ROS
2. Настроить папку сборки catkin'а. Для этого к CMake добавить флаг:
```
-DCATKIN_DEVEL_PREFIX=/home/<user>/<ros_workspace>/devel
```
3. Настроить путь сборки `/home/<user>/<ros_workspace>/build/<package>`

Без настройки пути сборка будет работать, но бинарник, запускаемый из IDE и бинарник, запускаемый через `rosrun`/`roslaunch` будут различаться.

Для CLion это делается так:
![](https://github.com/vstuhumanoid/guides/blob/master/img/clion_cmake_options.jpg?raw=true)
