Пакеты создаются при помощи утилиты catkin_create_pkg

## Создание пакета
```
$ cd ~/ros/src
$ catkin_create_pkg <package_name> roscpp std_msgs
```

`<package_name>` - соответственно, имя пакета, `roscpp std_msgs` - это перечисляются зависимости, которые будут добавлены в проект. Их можно изменить позже в файле CMakeLists.txt

## CMakeLists.txt
Проект был создан в папке `~/ros/src/<project_name>`. В этой папке есть CMakeLists.txt - этот файл конфигурирует зависимости, описывает цели сборки, какие используются исходники, библиотеки и т.п.

Сгенерированный CMakeLists.txt содержит много полезной информации с которой рекомендуется ознакомиться. Ниже приведен минимальный CMakeLists:

```cmake
cmake_minimum_required(VERSION 2.8.3)
project(test)

# Добавление зависимостей
find_package(catkin REQUIRED COMPONENTS
  roscpp
  std_msgs
)

# Создание пакета
catkin_package()

# Подключение дополнительных каталогов заголовочных файлов
include_directories(
  ${catkin_INCLUDE_DIRS}
)

# Описание цели сборки
# Исполняемый файл test_node, собирается из одного исходника src/test_node.cpp
add_executable(test_node src/test_node.cpp)

# Линковка библиотек к test_node
target_link_libraries(test_node  ${catkin_LIBRARIES})
```

## Простейшая нода
Пример простейшая нода ROS - просто печатает Hello World.

src/test_node.cpp
```c++
#include <iostream>
#include <ros/ros.h>
#include <std_msgs/String.h>

using namespace std;

int main(int argc, char** argv)
{
    // Обязательная инициализация ROS
    ros::init(argc, argv, "test_node");
    
    // Хэндлер текущей ноды, используется во всех коммуникационных операциях
    ros::NodeHandle node;
    
    // Настройка частоты в 1Гц
    ros::Rate rate(1);

    while(ros::ok())
    {
        ROS_INFO("Hello3");

        // Выполнение всяких нужных ROS-действий
        ros::spinOnce();
        
        // Задеркжа (delay until)
        rate.sleep();
    }


    return 0;
}
```

## Сборка и запуск
`catkin_make` собирает все проект в `~/ros/src`. 
```bash
$ cd ~/ros
$ catkin_make
```
**Внимание**: Для работы catkin_make нужно быть в директории `<ros workspace>`! 

`catkin_make` собирает все, что есть в `~/ros/src`. Если надо собрать один или несколько пакетов:
```bash
$ catkin_make --pkg <package A> <package B>
```
## Запуск ноды
Сначала необходимо запустить roscore, без него ничего не работает
```bash
$ roscore
```

И в другом терминале
```
$ rosrun test test_node
```

---

*Создано на основе туториалов: [Creating ROS package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage), [Writing a Simple Publisher and Subscriber (C++)](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29)*

* [Шпаргалка по CMake](https://ps-group.github.io/cxx/cmake_cheatsheet) (прям топ!)
* [Гайд по CMake](https://neerc.ifmo.ru/wiki/index.php?title=CMake_Tutorial)
* [Moar](https://habrahabr.ru/post/155467/)