# LABORATORIUM NR 3
## Pliki źródłowe
### 1)Folder scripts
dhconverter.py - program przeliczający zadane wartości z tabeli DH na reprezentację rotacji adekwatną dla URDF(rpy,xyz); korzystający z biblioteki json, która umożliwia nam czytanie z pliku dh.json, w którym zamieszcamy paramtery naszego robota w notacji DH; program rezultat końcowy zapisuje do pliku urdf.yaml

### 2)Folder yaml
dh.json - wpisujemy w tym pliku pozadane wartosci w notacji DH, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

urdf.yaml - plik o rozszerzeniu yaml, do ktorego zapisalismy paramtery poszczegolnych czlonow i stawow w formacie dogodnym dla urdf; ten wplik wczytujemy w naszych plikach urdf jako xacro i korzystamy z jego wartosci tak jak przy innych makrach

### 3)Folder urdf
static.urdf- utworzony przez nas plik urdf,zawierajacy model nieruchomego manipulatora; korzysta ze zdefiniowanych przez nas makr

moving.urdf- utworzony przez nas plik urdf,zawierajacy model manipulatora ruchomego z mozliwoscia manewrowania stawami. Pierwsze dwa stawy sa typu relovute, obracające się w pewnym zakresie, a trzecie prismatic: poruszające się wzdłuż jednej osi.

### 4)Folder launch
static.launch- uruchamia robotic_state_publisher, pobierając parametry z pliku static.urdf i pokazuje model tego manipulatora w rviz.

moving.launch- uruchamia robotic_state_publisher oraz joint_state_publisher, biorąc parametry z pliku moving.urdf. Uruchamia rviz, przedstawiając model robota, a także okno gui służące do zmiany położeń złącz.

## Jak wpisać zadane wartości i przeliczyć je za pomocą dhconverter.py
1) cd catkin_ws
2) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
3) cd src/solawa_rudnicki/anro2/yaml 
4) Wpisujemy odpowiednie wartosci DH do pliku dh.json
5) rosrun anro2 dhconverter.py

## Jak uruchomic 
### static/moving
1) cd catkin_ws
2) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
3) roslaunch anro2 static.launch 
LUB
   roslaunch anro2 moving.launch

## Mechanizmy komunikacji
### Grafy przedstawiajace komunikacje miedzy poszczegolnymi wezlami znajdziemy w katalogu graphs:
1)komunikacja z wykorzystaniem węzla NONKDL ->NONKDLgraph.png
1)komunikacja z wykorzystaniem węzla KDL -> KDLgraph.png
1)komunikacja z wykorzystaniem obu węzłów -> COMPARISIONgraph.png
