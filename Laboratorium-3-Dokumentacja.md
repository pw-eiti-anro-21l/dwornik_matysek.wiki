# Pliki
## Skrypty
###  _nonkdl_dkin.py_
- plik wykonawczy dla węzła obsługującego węzeł NONKDL_DKIN, który oblicza położenie kursora na podstawie metody analitycznej
- na początku program wczytuje parametry z pliku _params.yaml_ i tworzy subscribera dla tematu _joint_states_
- następnie na temacie _/pose_stamped_nonkdl_ publikowana jest nowa pozycja dla kursora
### _kdl_dkin.py_
- plik wykonawczy dla węzła obsługującego węzeł KDL_DKIN, który korzysta z biblioteki KDL
- podobnie jak poprzednio, program zaczyna się od inicjalizacji parametrów i subscribera
- potem tworzymy obiekt typu _Chain_, zawierający dane o połączeniach i orientacji stawów robota
- następnie tworzymy obiekt typu _JntArray_ i dodajemy do niego dane z topicu _joint_states_
- następnie wywołujemy _ChainFkSolverPos_recursive()_, który rozwiązuje prostą kinematykę
- rezultaty przetwarzamy na kwaternion i publikujemy na temacie _pose_stamped_kdl_
## Pliki związane z modelem
- _param.yaml_ - plik z parametrami ramienia
- _robot.rviz_ - plik umożliwiający wizualizację robota w RVIZie
- _robot.urdf.xacro.xml_ - plik definiujące parametry i ograniczenia ruchu ramion
# Schemat systemu
![Screenshot from 2021-04-25 16-45-47](https://user-images.githubusercontent.com/62253236/115998933-0208e600-a5ea-11eb-8440-04bec4b0468e.png)
# Tematy
## Publishery
- _/pose_stamped_kdl_
- _/pose_stamped_nonkdl_
## Subscribery
- _joint_poses_
# Testy
## Wykres wartości orientacji dla zmiany ustawień stawów z (0, 0, 0) na (-0,96; -0,13; 0,1)
![Screenshot from 2021-04-25 17-48-02](https://user-images.githubusercontent.com/62253236/116000129-45b21e80-a5ef-11eb-9c42-086d013e861b.png)
## Wykres wartości położenia dla zmiany ustawień stawów z (0, 0, 0) na (-2,53; 0,26; 0,03)
![Screenshot from 2021-04-25 17-53-36](https://user-images.githubusercontent.com/62253236/116000130-46e34b80-a5ef-11eb-8802-6d66351c1af3.png)
# Obserwacja
Wykresy dla obydwu wykresów mają zbliżone charakterystyki. Jednak, gdy na przykład przybliżymy drugi wykres, to możemy zobaczyć, że węzeł NONKDL_DKIN szybciej dostosowuje się do zmian, niż KDL_DKIN:
![Screenshot from 2021-04-25 17-54-01](https://user-images.githubusercontent.com/62253236/116000134-48147880-a5ef-11eb-8568-619bf528fa2a.png)

Możliwe, że obliczenia w funkcjach biblioteki KDL są bardziej złożone, niż te w węźle bez KDLa, przez co ten drugi działa szybciej