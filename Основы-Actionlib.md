Как создать простейший SimpleActionServer/Client с поддержкой отмены.

[Пример](https://github.com/vstuhumanoid/guides/tree/master/actionlib_test)
---
## Создание проекта
- [SimpleActionServer](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionServer%28ExecuteCallbackMethod%29)
- [SimpleActionClient](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient)

## Подробнее про работу SimpleActionServer
У SimpleActionServer можно указать два коллбека: 
 - `registerPreemptCallback`
 - `registerGoalCallback`

Скорее всего, `registerGoalCallback` - это не тот коллбек, который вы ищите.
![](https://www.likeni.ru/upload/medialibrary/230/5.gif)

Поведение SimpleActionServer, когда указан goal callback:
 - Если отправлена одна задача, а до ее завершения другая, то до тех пор, пока не завершится обработчик первой, со второй происходить ничего не будет. После завершения обработчика первой, будет снова вызван указанный goal callback
 - Никаких preempt callback не вызывается, `isPreemptRequested`, `isNewGoalAvailable` всегда `false`.
 - Нельзя отменить

Чтобы поддерживать более сложное поведение и отмену, нужно указать execute callback:
```c++
TestServer(ros::NodeHandle& nh, string server_name)
            :as_(nh, server_name, boost::bind(&TestServer::execute_cb, this, _1), false)
{
    as_.registerPreemptCallback(boost::bind(&TestServer::preempt_cb, this));
    as_.start();
}
```

Поведение SimpleActionServer в таком случае:
 - Если отправлена одна задача, а до ее завершения другая, то будет вызван указанный preempt callback, установлены флаги `isPreemptRequested`, `isNewGoalAvailable`
 - После завершения текущей задачи, будет снова вызван execute callback для новой задачи
 - Если задача отменена, то будет вызван указанный preempt callback, установлены флаги `isPreemptRequested`

Соответственно, можно проверять в процессе выполнения задачи эти флаги и соответствующим образом реагировать на события. Например:
 - Завершать текущую задачу при отмене и отправлять `setAborted`
 - Завершать текущую задачу при начале новой  и отправлять `setPreempted`
 - Или наоборот, продолжать текущую задачу, а новая начнется после ее завершения

#### ВНИМАНИЕ
Вариант с продолжением текущей задачи при появлении новой не поддерживает отмену. Потому что при отмене будет установлен флаг `isPreemptRequested`, но он уже и так поднят, и `isNewGoalAvailable` тоже поднят, и нельзя понять, это отмена или новая задача. Если требуется такое поведение, кажется, SimpleActionServer не подходит.