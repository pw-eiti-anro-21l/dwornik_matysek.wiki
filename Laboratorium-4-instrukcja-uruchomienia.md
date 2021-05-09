Po skompilowaniu kodu:

Węzeł jint:
- w pierwszym terminale: _ros2 launch my_urdf rviz.launch.py_
- w drugim terminale: _ros2 launch my_urdf model.launch.py_
- w trzecim terminale: _ros2 run my_urdf service_
- w czwartym terminale: _ros2 run my_urdf client (wychylenia stawów, czas, metoda interpolacji*)_

Węzeł oint:
- w pierwszym terminale: _ros2 launch my_urdf rviz.launch.py_
- w drugim terminale: _ros2 run my_urdf service2_
- w trzecim terminale: _ros2 run my_urdf client2 (parametry xyz i rpy, czas, metoda interpolacji*)_

*dla interpolacji liniowej, należy wpisać 0, a dla nieliniowej 1