# **Pliki źródłowe**
W katalogu domowym można dostrzec pliki _package.xml_, _setup.cfg_ i _setup.py_ .
Ten pierwszy jest plikiem z metadanymi pakietu. W nim, w zakładce "export", mamy zadeklarowane, żeby ROS mógł kompilować kod napisany w pythonie.
Plik setup.cfg umożliwia znalezienie plików wykonawczych dla pakietu.
Plik setup.py umożliwia zainstalowanie pakietu.

W katalogu _launch_ znajduje się plik turtlesim_launch.py, który uruchamia dwie nody: turtlesim i lab1.

W katalogu _lab1_ znajduje się plik źródłowy o nazwie _publisher.py_.

## **Uruchamianie pakietu**
Aby uruchomić pakiet, należy wpisać komendę:

_ros2 launch lab1 turtlesim_launch_
## **Działanie programu**

W _publisher.py_, tworzymy klasę _Publisher_, dziedzicząca po _Node_. W konstruktorze deklarujemy publishera, który będzie wysyłał dane na topicu _/turtle1/cmd_vel_. Potem, definiujemy parametry naszego węzła sterującego. W tym przypadku, są to klawisze, które wykorzystujemy do sterowania. Jako domyślne klawisze, ustawiamy typowe dla gier komputerowych sterowanie WASD. Oprócz tego, definiujemy zegar, który będzie ciągle wykonywał funkcję _self.control_ w okresie czasu określonym przez zmienną _timer_period_ (w tym wypadku, 2 sekundy).

Aby umożliwić sterowanie żółwiem klawiaturą, użyliśmy biblioteki _curses_, która umożliwia rejestrowanie inputów z klawiatury.

Funkcja _self.control_ ma na celu publikowanie prędkości dla żółwia. Na początku, pobieramy obecne parametry węzła, definiujące nasze obecne klawisze sterujące. Następnie, wywołujemy funkcję _input_char_. W niej wywołujemy funkcję getch(), która pobiera wejścia z klawiatury w postaci kodu ASCII. Jeśli wartość znajduje się w określonym przedziale, to zwracany jest znak odpowiadający kodowi ASCII. Gdy na wejściu nie ma żadnych danych, funkcja zwraca 0.

Po odebraniu danych wejściowych, wracamy do funkcji _self.control_ i jeśli naciśnięty klawisz należy do klawiszy zdefiniowanych w parametrach, to węzeł lab1 wysyła wiadomość z prędkością dla żółwia do turtlesim, po czym funkcja na końcu wywołuje samą siebie. Jeśli został wciśnięty błedny klawisz albo nie został wciśnięty żaden klawisz, to funkcja zostaje przerwana i działa zgodnie z początkowo zadeklarowanym timerem.

# Schemat struktury systemu

![dsfsdf](https://user-images.githubusercontent.com/62253236/111912931-18140b80-8a6c-11eb-988d-2ec20ae8e9ee.jpg)



