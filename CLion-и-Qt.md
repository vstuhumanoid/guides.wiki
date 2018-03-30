Как создавать приложения Qt (в том числе, графические) в CLion

## Как редактировать ui файлы

### QtDesigner
Для редактирования `.ui` файлов используется QtDesigner. Также для редактирования можно использовать QtCreator, но он не умеет создавать  новый `.ui` файл, только проекты.

#### Установка
```bash
$ sudo apt install qt4-designer
```
qt5-designer не существует, но ничего страшного.

#### Установка как приложения по-умолчанию
Необходимо сделать, чтобы `.ui` файлы открывались с помощью QtDesigner. К сожалению, он не присутствует в списке "открыть с помощью". Чтобы это исправить, отредактируйте файл `/usr/share/applications/designer-qt4.desktop`:

```bash
$ sudo nano /usr/share/applications/designer-qt4.desktop
```
Добавьте `%F` в строку `Exec`, как показано ниже:

```ini
[Desktop Entry]
Categories=Qt;Development;GUIDesigner;
Exec=/usr/bin/designer-qt4 %F
Name=Qt 4 Designer
GenericName=Interface Designer
```
Это означает, что приложение может принимать аргументы командной строки. Это позволит системе добавить его в список "открыть с помощью".

Теперь возьмите файл `.ui` и выберете "Свойства". На вкладке "Открыть с помощью" выберете `Qt 4 дизайнер` и установите его по-умолчанию.

![](https://i.imgur.com/L6f14m4.png)

### CLion
Теперь надо настроить CLion, чтобы открывал файлы `.ui` в QtDesigner. По-умолчанию CLion открывает `.ui` файлы в своем редакторе. Надо зайти в `File - Settings - Editor - File Types` и найти там пункт `Qt UI Designer Form`. У него надо удалить все зарегистрированные паттерны. Теперь CLion не знает о `.ui` файлах.

![](https://i.imgur.com/ftJsUUq.png)

Теперь добавьте новый/существующий файл в проект. CLion спросит, как отрывать этот файл. Выберите: `Open matching files in associated application`:

![](https://i.imgur.com/kuBEiNR.png)

Все. Теперь можно открывать и редактировать `.ui` файлы из CLion.

```
ПРИМЕЧАНИЕ

При открытии пустого файла QtDeisgner сообщит об ошибке и предложит создать новый. Создайте новый файл
и сохраните его с заменой вместо пустого. 
```

## Сборка проекта Qt с помощью CMake

[Пример проекта Qt](https://github.com/vstuhumanoid/guides/tree/master/qt_test)

Вот минимальный CMakeLists.txt для проекта Qt с GUI:
```CMake
cmake_minimum_required(VERSION 3.9)
project(qt_test)

set(CMAKE_AUTOMOC ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD 14)

find_package (Qt5Core)
find_package (Qt5Widgets)

# Определяем цель сборки
qt5_wrap_ui(QT_TEST_UI_HEADERS  mainwindow/mainwindow.ui)                           # UI-файлы
add_executable(qt_test main.cpp mainwindow/mainwindow.cpp ${QT_TEST_UI_HEADERS})    # Исполняемые файлы
target_link_libraries(qt_test ${Qt5Core_LIBRARIES} ${Qt5Widgets_LIBRARIES})         # Линковка библиотек
```
Обратите внимание на макрос `qt5_wrap_ui`, который осуществляет генерацию `.h` файлов по `.ui` файлам. Также результат работы этого макроса, который сохранен в переменную `QT_TEST_UI_HEADERS`, добавить в список исполняемых файлов, иначе он не будет найден при `#include`.

**main.cpp**
```c++
#include "mainwindow/mainwindow.h"

int main(int argc, char** argv)
{
    QApplication app(argc, argv);
    MainWindow w;
    w.show();

    return app.exec();
}
```

**mainwindow.h**
```c++
#ifndef QT_TEST_MAINWINDOW_H
#define QT_TEST_MAINWINDOW_H

#include <QtWidgets>

namespace  Ui {
    class MainWindow;
}

class MainWindow : public QMainWindow
{
    Q_OBJECT

public:
    explicit MainWindow(QWidget* parent = nullptr);
    ~MainWindow();
private:
    Ui::MainWindow* ui;
};


#endif //QT_TEST_MAINWINDOW_H
```

**mainwindow.cpp**
```c++
#include "mainwindow.h"
#include "ui_mainwindow.h"

MainWindow::MainWindow(QWidget *parent) :
        QMainWindow(parent),
        ui(new Ui::MainWindow)
{
    ui->setupUi(this);
}

MainWindow::~MainWindow()
{
    delete ui;
}
```