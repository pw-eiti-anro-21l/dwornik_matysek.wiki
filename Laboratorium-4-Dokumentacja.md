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

![Screenshot from 2021-05-09 19-26-42](https://user-images.githubusercontent.com/62253236/117581373-b03d8100-b0fc-11eb-9240-918dcb56a610.png)
# Schemat systemu (oint)

![Screenshot from 2021-05-09 19-24-38](https://user-images.githubusercontent.com/62253236/117581377-b29fdb00-b0fc-11eb-8dc0-2ecef4490b44.png)
# Tematy
## Publishery
### Jint
- /joint_states
- /marker_pose
- /pose_stamped_nonkdl
### Oint
- /pose_stamped_lab4
- /marker_pose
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

# Testy
## Jint
### Zrzut ekrazu z rviza
- interpolacja liniowa

![Screenshot from 2021-05-09 19-56-51](https://user-images.githubusercontent.com/62253236/117582186-1af0bb80-b101-11eb-86d2-2e9964a8a979.png)

- interpolacja nieliniowa

![Screenshot from 2021-05-09 19-58-59](https://user-images.githubusercontent.com/62253236/117582194-1fb56f80-b101-11eb-8dc5-78c2c9403ecb.png)

### Wykresy zmiany położenia dla ruchu z pozycji [0; 0; 0] do [-1; 0,5; 0,1] w ciągu 1 sekundy
- interpolacja liniowa

![Screenshot from 2021-05-09 19-50-30](https://user-images.githubusercontent.com/62253236/117582198-22b06000-b101-11eb-8cf2-4ca99ff82f75.png)

- interpolacja nieliniowa

![Screenshot from 2021-05-09 19-51-31](https://user-images.githubusercontent.com/62253236/117582199-247a2380-b101-11eb-94d2-ede8bfac9054.png)

## Oint
### Zrzut ekrazu z rviza
- interpolacja liniowa

![Screenshot from 2021-05-09 19-59-25](https://user-images.githubusercontent.com/62253236/117582707-a10e0180-b103-11eb-92ed-b4683c69fac1.png)

- interpolacja nieliniowa

![Screenshot from 2021-05-09 20-19-50](https://user-images.githubusercontent.com/62253236/117582779-f4804f80-b103-11eb-92ef-e81938cf6eff.png)
### Wykresy zmiany położenia dla ruchu z pozycji [0; 0; 0; 0; 0; 0] do [0; 3; 1; 0,5; 0,5; 0,5] w czasie jednej sekundy
- interpolacja liniowa
![Screenshot from 2021-05-09 20-14-22](https://user-images.githubusercontent.com/62253236/117582708-a23f2e80-b103-11eb-9da9-eb27b54f8c1f.png)

![Screenshot from 2021-05-09 20-17-24](https://user-images.githubusercontent.com/62253236/117582711-a408f200-b103-11eb-9744-3751a6192569.png)

- interpolacja nieliniowa

![Screenshot from 2021-05-09 20-22-40](https://user-images.githubusercontent.com/62253236/117582881-7a9c9600-b104-11eb-8d96-579f5188e372.png)

![Screenshot from 2021-05-09 20-23-14](https://user-images.githubusercontent.com/62253236/117582882-7c665980-b104-11eb-9859-4db9f4fb0005.png)