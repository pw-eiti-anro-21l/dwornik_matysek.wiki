# Pliki
## Pliki launch
- _rviz.launch.py_ - plik uruchamiający rviza
- _model.launch.py_ - plik ładujący model robota
## Pliki skryptowe
- _jint_control_srv.py_ - plik z interfejsem usługi jint
- _jint.py_ - plik wykonawczy usługi jint
- _oint_control_srv.py_ - plik z interfejsem usługi oint
- _oint.py_ - plik wykonawczy usługi oint
# Schemat systemu (jint)
# Schemat systemu (oint)
# Tematy
## Publishery
## Subscribery
# Działanie
Każdy z węzłów realizuje interpolację na 2 sposoby: liniowo i nieliniowo
## Interpolacja liniowa
Znając punkt początkowy i końcowy można wytyczyć liniową trajektorię ruchu według poniższego wzoru:
![Screenshot from 2021-05-09 18-55-01](https://user-images.githubusercontent.com/62253236/117580921-77041180-b0fa-11eb-930d-3239a600a7ca.png)
## Interpolacja nieliniowa
W tym przypadku stawy manipulatora będą zmieniać położenie w zależności od funkcji wielomianowej trzeciego stopnia:
![Screenshot from 2021-05-09 19-06-12](https://user-images.githubusercontent.com/62253236/117580925-78cdd500-b0fa-11eb-9fb9-1e98805b78df.png)

Zakładamy, że prędkość ruch na początku i na końcu jest zerowa. Na podstawie poniższych warunków:

![Screenshot from 2021-05-09 19-06-23](https://user-images.githubusercontent.com/62253236/117580928-7a979880-b0fa-11eb-9fe2-7ff71a25732f.png)

Możemy wyznaczyć wartości współczynników funkcji:


![Screenshot from 2021-05-09 19-14-17](https://user-images.githubusercontent.com/62253236/117580994-c77b6f00-b0fa-11eb-94c2-1324813de430.png)
#Testy
## Jint
### Zrzut ekrazu z rviza
### Wykresy zmiany położenia dla ruchu z pozycji [0; 0; 0] do []
## Oint
### Zrzut ekrazu z rviza
### Wykresy zmiany położenia dla ruchu z pozycji [0; 0; 0] do []