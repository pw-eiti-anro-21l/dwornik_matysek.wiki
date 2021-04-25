# Pliki launch

_demo.launch.py_ - plik uruchamiający węzeł _robot_state_publisher_


_rviz.launch.py_ - plik uruchamiający Rviza i przekazujący plik _robot.rviz_

# Pliki wykonywalne

_state_publisher.py_ - plik wykonawczy dla węzła _robot_state_publisher_


_DH-rpy.py_ - plik służący do przekształcenia macierzy DH na RPY

# Manipulator

## Tablica DH

![jjj](https://user-images.githubusercontent.com/62253236/114323491-c4a25400-9b25-11eb-940f-3c3a6605bb64.png)


## Pliki związane z manipulatorem

_robot.rviz_ - plik z modelem manipulatora


_robot.urdf.xml_ - plik z parametrami zadanymi w tablicy DH

![Screenshot from 2021-04-12 09-57-22](https://user-images.githubusercontent.com/62253236/114360670-951b3800-9b75-11eb-9410-7ea5807eadae.png)

Manipulatorem można sterować za pomocą _joint_state_publisher_gui_

# Publikowane tematy
- _/tf_
- _/joint_state_
# Schemat struktury systemu

![114322376-2fe92780-9b20-11eb-99df-d904f94719fe](https://user-images.githubusercontent.com/62253236/114323467-a177a480-9b25-11eb-86fa-0bc33ab1cc41.png)