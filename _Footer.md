# LABORATORIUM NR 3
## Pliki źródłowe
### 1)Folder scripts
dhconverter.py - program przeliczający zadane wartości z tabeli DH na reprezentację rotacji adekwatną dla URDF(rpy,xyz); korzystający z biblioteki json, która umożliwia nam czytanie z pliku dh.json, w którym zamieszcamy paramtery naszego robota w notacji DH; program rezultat końcowy zapisuje do pliku urdf.yaml

NONKDL_DKIN.py - program wczytujący parametry z pliku dh.json oraz scope.json ; odczytujący z joint_state_publisher kąty złącz, jeżeli wartości znajdują się w dozwolonym zakresie; obliczający kinematykę prostą bez użycia biblioteki KDL; po kolei tworzy poszczególne macierze jednorodne, wymnaża je otrzymując wynikową macierz będącą rozwiązaniem kinematyki prostej; publikuje wynik w postaci obiektu PoseStamped na temacie nkdl_pose oraz w postaci Marker na temacie nkdl_visual

KDL_DKIN.py - program wczytujący parametry z pliku dh.json oraz scope.json; obliczający kinematykę prostą z użyciem biblioteki KDL; po kolei tworzy kolejne segmenty tworząc układ z parametrów DH, a na dostępnie segment dodaje do łańcucha kinematycznego; następnie odczytuje wartości złączy z joint_state_publisher'a, jeżeli wartości znajdują się dozwolonym zakresie, na ich podstawie obliczą kinematykę prostą robota, a następnie publikuje wynik w postaci obiektu PoseStamped na temacie kdl_pose oraz w postaci Marker na temacie kdl_visual

### 2)Folder yaml
scope.json - wpisujemy w tym pliku ograniczenia kinematyki co do zakresu ruchu stawów, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

dh.json - wpisujemy w tym pliku pozadane wartosci w notacji DH, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

urdf.yaml - plik o rozszerzeniu yaml, do ktorego zapisalismy paramtery poszczegolnych czlonow i stawow w formacie dogodnym dla urdf; ten wplik wczytujemy w naszych plikach urdf jako xacro i korzystamy z jego wartosci tak jak przy innych makrach

### 3)Folder urdf

moving.urdf- utworzony przez nas plik urdf,zawierajacy model manipulatora ruchomego z mozliwoscia manewrowania stawami. Pierwsze dwa stawy sa typu relovute, obracające się w pewnym zakresie, a trzecie prismatic: poruszające się wzdłuż jednej osi.

### 4)Folder launch

kdl.launch -  uruchamia robotic_state_publisher,joint_state_publisher oraz węzeł KDL(obliczający kinematykę prostą końcówki z wykorzystaniem biblioteki KDL, publikujący wynik w postaci obiektu PostStamped oraz obiektu Marker)

nonkdl.launch -  uruchamia robotic_state_publisher,joint_state_publisher oraz węzeł NONKDL(obliczający kinematykę prostą końcówki bez wykorzystania biblioteki KDL, publikujący wynik w postaci obiektu PostStamped oraz obiektu Marker)

comparision.launch -  uruchamia robotic_state_publisher,joint_state_publisher,węzeł NONKDL oraz węzeł KDL (umożliwiając porównanie działania obliczania prostej kinematyki z użyciem biblioteki KDL oraz bez jej użycia)
### 5)Folder rviz
comparision.rviz- plik konfiguracyjny rviz dla comparsion.launch

kdl.rviz- plik konfiguracyjny rviz dla kdl.launch 

nonkdl.rviz- plik konfiguracyjny rviz dla nonkdl.launch 

## Jak wpisać zadane wartości i przeliczyć je za pomocą dhconverter.py
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/yaml 
3) Wpisujemy odpowiednie wartosci DH do pliku dh.json
4) rosrun anro2 dhconverter.py

## Jak wpisać zadane wartości ograniczenia kinematyki co do zakresu ruchu stawów
1) Wpisujemy odpowiednie wartosci DH do pliku scope.json

## Jak uruchomic ( tylko NONKDL )
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/launch
3) roslaunch nonkdl.launch

## Jak uruchomic ( tylko KDL )
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/launch
3) roslaunch kdl.launch

## Jak uruchomic ( KDL i NONKDL )
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/launch
3) roslaunch comparision.launch


## Mechanizmy komunikacji
### Grafy przedstawiajace komunikacje miedzy poszczegolnymi wezlami znajdziemy w katalogu graphs:
1) komunikacja z wykorzystaniem węzla NONKDL ->NONKDLgraph.png
2) komunikacja z wykorzystaniem węzla KDL -> KDLgraph.png
3) komunikacja z wykorzystaniem obu węzłów -> COMPARISIONgraph.png

## Porównawcza wizualizacja graficzna rozwiązania kinematyki prostej
### NONKDL -> fioletowa sfera(Marker), czerwona strzałka(PoseStamped)
### KDL -> zielony sześcian(Marker), zielona strzałka(PoseStamped)

### Zadane wartości kątów w stawach spełniają ograniczenia

![](https://i.postimg.cc/prwx4VHs/inscope.png)

### Zadane wartości kątów w stawach nie spełniają ograniczeń

![](https://i.postimg.cc/dtj8qh7P/outofscope.png)
