# Pliki

## Pliki launch
- rviz.launch.py - plik uruchamiający rviza
- lab5.launch.py - plik ładujący model robota oraz uruchamiający węzły ocmd, oint i ikin

## Pliki skryptowe
- oint.py - klient usługi oint
- oint_control_srv.py - plik z interfejsem usługi oint
- ikin.py - plik, który rozwiązuje odwróconą kinematykę, na podstawie otrzymanej zadanej pozycji
- ocmd.py - plik, który zadaje węzłowi oint ruch po prostokącie lub elipsie

# Schemat systemu
![Screenshot from 2021-05-23 18-54-10](https://user-images.githubusercontent.com/62253236/119269509-52c72b00-bbf8-11eb-81bb-89106052f194.png)
# Tematy
## Publishery
### Oint
- /pose_stamped_lab4
- /marker_pose
### Ikin
- /joint_states
## Subscribery
### Ikin
- /pose_stamped_lab4

# Działanie

Aby zadane położenie zamienić na zmiany kątów i wysunięć poszczególnych stawów manipulatora, musimy rozwiązać zadanie kinematyki odwrotnej. W tym celu musimy wyznaczyć macierz przekształcenia końcówki naszego manipulatora. Po wymnożeniu wszystkich składowych macierzy transformacji, wygląda ona następująco:

![CodeCogsEqn](https://user-images.githubusercontent.com/62253236/119261513-0ec42e00-bbd8-11eb-9e37-1e9dfa35a1c6.png)

W ostatniej kolumnie znajduje się położenie końcówki,które można wyznaczyć na podstawie układu równań:

![równania](https://user-images.githubusercontent.com/62253236/119263886-34096a00-bbe1-11eb-9de4-e4fdde199f61.png)

Na jego podstawie możemy wyznaczyć następujące rozwiązania:

![wyniki](https://user-images.githubusercontent.com/62253236/119264180-5bad0200-bbe2-11eb-9332-f814e4a5c649.png)

Oczywiście w ciągu obliczeń może potencjalnie dojść do sytuacji, w której, w ciągu obliczeń może się okazać, że wyznaczona wartość cosinusa kąta phi 2 może wychodzić poza zakres wartości cosinusa, co będzie oznaczać, że zadane położenie będzie niemożliwe do osiągnięcia.
Dodatkowym ograniczeniem będą ograniczenia kinematyczne manipulatora, które również zmniejszają pulę możliwych do osiągnięcia współrzędnych.

# Wykresy
Wyznaczanie eliptycznej trajektorii

![Screenshot from 2021-05-23 18-56-21](https://user-images.githubusercontent.com/62253236/119269564-9de13e00-bbf8-11eb-88a7-e83c01a3b867.png)
Wyznaczanie prostokątnej trajektorii

![Screenshot from 2021-05-23 19-39-12](https://user-images.githubusercontent.com/62253236/119270784-a0df2d00-bbfe-11eb-8fdc-247b1372399f.png)

Wykres porównujący położenia wyznaczone przez węzeł nonkdl i zadane położenia:
![Screenshot from 2021-05-23 19-24-26](https://user-images.githubusercontent.com/62253236/119270394-c1a68300-bbfc-11eb-97c7-f5dc643ae876.png)
