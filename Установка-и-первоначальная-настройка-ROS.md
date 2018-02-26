# Установка и первоначальная настройка ROS
## Выбор версии ROS
Стабильная на текущий момент версия ROS - Kinetic. Последняя - Lunar.

|Версия  | Поддержка                                                             |
|--------|-----------------------------------------------------------------------|  
|Kinetic | Ubuntu 15.10, 16.04 (+armhf, arm64), Debian Jessie (+arm64)           |
|Lunar   | Ubuntu 16.04 (+ armhf, arm64), 16.10, 17.04, Debian Stretch (+ arm64) | 

## Установка ROS

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update
sudo apt-get install ros-<ros-version>-desktop-full
```
Версии:
 * ros-kinetic-desktop-full
 * ros-lunar-desktop-full

Версии ROS

|Версия               | Описание                                                                   |
|---------------------|----------------------------------------------------------------------------|
|ros-***-desktop-full |ROS, rqt, rviz, общие библиотеки, 2D/3D симуляторы, навигация, 2D/3D зрение |
|ros-***-desktop      |ROS, rqt, rviz, общие библиотеки                                            |
|ros-***-base         |ROS, без GUI                                                                |

## Настройка окружения ROS

Обновление rosdep
```bash
sudo rosdep init
sudo rosdep fix-permissions
rosdep update
```

Добавить следующую строку в `~/.bashrc`: `source /opt/ros/kinetic/setup.bash`
```bash
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc  # Либо вручную редактором
source ~/.bashrc
```

Создать директории для проектов ROS
```bash
mkdir ~/ros
mkdir ~/ros/src
cd ~/ros
catkin_make
```
Будут созданы директории `ros/devel` и `ros/build`.

Добавить следующую строку в `~/.bashrc`: `source ~/ros/devel/setup.bash`
```bash
echo "~/ros/devel/setup.bash" >> ~/.bashrc  # Либо вручную редактором
source ~/.bashrc
```

### Готово!