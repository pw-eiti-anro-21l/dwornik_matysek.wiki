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
